# This file is available under the following license:
# under AGPL 3 (LICENSE.TXT) Copyright 2027 Torsten Friebe <tfr@users.sourceforge.net>
# FROM dhi.io/tomcat:10-jdk17-debian
FROM tomcat:9-jdk8-temurin

ARG BUILD_DATE
ARG VCS_REF
ARG VCS_URL

LABEL maintainer="lat/lon GmbH <info@lat-lon.de>" \
    "org.opencontainers.image.description"="deegree security proxy (DSP)" \
	"org.opencontainers.image.licenses"="GNU Affero General Public License 3 & others" \
	"org.opencontainers.image.url"="https://github.com/lat-lon/deegree-securityproxy" \
	"org.opencontainers.image.created"="${BUILD_DATE}" \
    "org.opencontainers.image.source"="${VCS_URL}" \
    "org.opencontainers.image.revision"="${VCS_REF}" \
	"org.opencontainers.image.vendor"="lat/lon GmbH"

ADD target/deegree-securityproxy-webservice-*.war /usr/local/tomcat/webapps/deegree-securityproxy.war