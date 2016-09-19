The StoryMap authoring tool takes a while to set up locally because it
relies on connecting to a database, file store and the Google authentication
platform. The steps below aren't the only way to set it up, but they are the
simplest for getting the tool up and running.

Note that this will only work for OS X, Linux and Windows with a Bash shell
installed.

## 1. Install dependencies

In order to run the StoryMap authoring tool locally, you first need to install

* [MongoDB](https://www.mongodb.com/)
* [Minio](https://minio.io/) - both the `minio` server and `mc` client

Follow the "Getting Started" instructions for your platform for each tool. The
rest of this guide assumes you have both a MongoDB server and a Minio server
running with their default settings, and that you know how to run the Minio
client tool `mc`. It also assumes that you run the StoryMap server on its
default address of `localhost:5000`. If your setup is different, please
substitute your own addresses and configuration in the commands below.

## 2. Create a Minio bucket

This will function as a local clone of Amazon S3, and will be used for storing
uploaded files and published content for your StoryMap.

First, connect the client to your local Minio server using the command:

`mc config host add localhost http://localhost:9000 <access_key> <secret_key>`

Replace `<access_key>` and `<secret_key>` with the access key and secret key
for your Minio server. They should be printed in the output of the
`minio server` command.

Next, create a bucket to store your StoryMaps:

`mc mb localhost/storymapjs`

Finally, in order to view the files you upload to the authoring tool, the
bucket needs to allow public downloads. Turn them on using:

`mc policy download localhost/storymapjs`

## 3. Set up Google authentication

To make StoryMap's Google authentication work, you will need to make your own
Google API app and point it to the correct local URLs. To do this, go to
https://console.developers.google.com and create an app called "StoryMapJS" or
whatever other name you prefer.

With that app selected, go to the `Credentials` tab and click
`Create credentials > OAuth client ID`. Set the type to "Web application", give
it whatever name you like, and fill in the "Restrictions" like so:

**Authorised JavaScript Origins**: `http://localhost:5000` and `http://127.0.0.1:5000`

**Authorised redirect URIs**: `http://localhost:5000/google/auth/verify` and `http://127.0.0.1:5000/google/auth/verify`

Keep the webpage open, because you'll need to copy the "Client ID" and
"Client secret" in the next step.

## 4. Set up environment variables

In your StoryMapJS directory, copy `env.sh.example` to `env.sh` and edit the
environment variables there to point to your MongoDB, Minio and Google auth.

In particular, replace these variables with the appropriate values:

```bash
# MongoDB settings
export DB_ENGINE__DEFAULT="mongo"
export DB_HOST__DEFAULT="localhost"
export DB_PORT__DEFAULT="27017"
export DB_NAME__DEFAULT="storymapjs"

# S3 storage settings
export AWS_REGION_NAME="us-east-1"
export AWS_STORAGE_BUCKET_URL="http://localhost:9000/"
export AWS_STORAGE_BUCKET_NAME="storymapjs"
export AWS_STORAGE_BUCKET_KEY="local"
export AWS_ACCESS_KEY_ID="<your minio access key goes here>"
export AWS_SECRET_ACCESS_KEY="<your minio secret key goes here>"

# Google authentication keys
export GOOGLE_CLIENT_ID="<your google client id goes here>"
export GOOGLE_CLIENT_SECRET="<your google client secret goes here>"
```

## 5. Test it!

You should now be able to install dependencies and run a local server using:

```
pip install -r requirements.txt
source env.sh
fab serve
```

If everything works, you should be able to visit `http://localhost:5000/select/`
and start building a StoryMap!