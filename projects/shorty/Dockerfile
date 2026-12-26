# Created by `tsootr new --service`. The program is one self-contained file,
# so the image holds nothing else.
FROM scratch
COPY target/release/shorty /shorty
ENV SHORTY_DB=/data/shorty.db
VOLUME /data
EXPOSE 8080
ENTRYPOINT ["/shorty"]
