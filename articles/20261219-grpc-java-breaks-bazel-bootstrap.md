---
title: "grpc-java breaks bazel-bootstrap"
emoji: "🪔"
type: "tech"
topics: ["Debian"]
published: false
---

# grpc-java breaks bazel-bootstrap

`bazel-bootstrap` in Debian unstable stopped working in December 2026.
`bazel` exits with `Server crashed during startup`, and the server log
shows why:

```
java.lang.UnsupportedOperationException
        at io.grpc.netty.AbstractHttp2Headers.iterator(AbstractHttp2Headers.java:500)
        at io.netty.handler.codec.http2.DefaultHttp2ConnectionDecoder.validatePseudoHeadersDirection(...)
```

Debian's `libgrpc-java` 1.41.3 does not implement `Http2Headers.iterator()`,
which Netty 4.1.140 now calls for RFC 9113 pseudo-header validation.
Upstream grpc-java implemented it in 1.55.0, so grpc-java < 1.55 and
Netty >= 4.1.140 cannot work together.

I reported this to Debian:

* [Bug #1157651: bazel-bootstrap stops working](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157651)
* [Bug #1157713: libgrpc-java server rejects all requests with libnetty-java 1:4.1.140-1](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157713)

The latter includes a backport of the upstream fix, and there is also a
broader merge request by Paul Liu:

* [salsa MR!3: Add netty-4.1.140-http2headers.patch](https://salsa.debian.org/java-team/grpc-java/-/merge_requests/3)

With `grpc-java` 1.41.3+ds-6 built from that MR, `bazel-bootstrap`
7.7.1+ds-9 works again. As of 2026-12-19, unstable still has
1.41.3+ds-5 and the MR is open.
