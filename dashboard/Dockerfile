FROM node:16.20.0-alpine

# set working directory
WORKDIR /app

ENV DIRECTORY dashboard

# install app dependencies
COPY $DIRECTORY/package*.json ./
RUN npm ci

# add app
COPY ./$DIRECTORY ./

# start app
CMD ["npm", "start"]