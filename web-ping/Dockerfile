FROM diamol/node:2e

CMD ["node", "/web-ping/app.js"]

ENV TARGET="yingruikj.cn" \
    METHOD="HEAD" \
    INTERVAL="30000"

WORKDIR /web-ping
COPY app.js .


