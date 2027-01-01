FROM mcr.microsoft.com/playwright:v1.66.1-noble@sha256:6e51ecafc37cbc4a35e851b5610767561f89e7f0de7d2e91032b74a24f854199
WORKDIR /tests
COPY package.json package-lock.json /tests/
RUN npm ci --ignore-scripts --no-audit --no-fund
COPY playwright.config.js /tests/playwright.config.js
COPY tests /tests/tests
CMD ["npm", "test"]
