FROM node

WORKDIR /app 

# Install git (node image does not include git)
RUN apt-get update && apt-get install -y git

# Clone project from GitHub
RUN git clone https://github.com/shivamnagapure/Dockerizing_node_project .

# Install dependencies
RUN npm install

ENV PORT=3000

#EXPOSE=3000

CMD ["npm", "start"]

#docker build -t app-from-github-with-env .
#docker run -it --init --publish 3000:3001 app-from-github-with-env:latest
#docker run -it --init -p 3000:3001 app-from-github-with-env:latest (shortcut)
#docker run -it --init -P app-from-github-with-env:latest (with EXPOSE 3000)

