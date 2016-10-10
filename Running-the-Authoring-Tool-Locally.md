The StoryMap authoring tool is non-trivial to set up locally as it relies on 3 things:
a **database** a **file store** (i.e. AWS or a local equivalent) and the **Google authentication platform**.
These steps are the simplest way we have found to get the tool up and running.

**Note:** this will only work for *OS X*, *Linux* and *Windows with a Bash shell*
installed.

## 0. File Store Options
There are 3 ways you can choose to handle the storage for the authoring tool.
### Test Mode
Simplest option. Storage is non-permanent (only lasts per session).
### Using External Storage
This option uses the AWS.
Best and most reliable option. this is how authoring tool is run in production.
### Using Local Storage
Using Minio.  *(Not Recommended)*
Gives free local permanent storage. Requires use of the `302-master` branch. 
This option was created for development without the use of AWS and is not fully feature complete but it does the job.

Decide which option is best for your environment/use case and then continue to the next step.

## 1. Dependencies

In order to run the StoryMap authoring tool locally, you first need to set-up:

* [Python 2.7](https://www.python.org/downloads/) - including pip
* [fablib](https://github.com/NUKnightLab/fablib) - Place in project's parent directory. Follow appropriate setup guide.
* [MongoDB](https://www.mongodb.com/)
* Your File Store Option
  * Test mode - No action needed. 
  * [AWS S3](http://docs.aws.amazon.com/AmazonS3/latest/gsg/SigningUpforS3.html) 
  * [Minio](https://minio.io/)
    - both the `minio` server and `mc` client. 


Follow the "Getting Started" instructions for your platform for each tool. The
rest of this guide assumes you have both a MongoDB server and a Storage server
running with their default settings, It also assumes that you run the StoryMap 
server on its default address of `localhost:5000`. If you are using Minio we 
assume you know how to run the Minio client tool `mc`. If your setup is different, 
please substitute your own addresses and configuration in the commands below.

## 2. Create a Bucket

### Test Mode:
No action needed.

### AWS
[Use the instructions provided on the AWS website.](http://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html).

### Minio 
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

### Test Mode:
No action needed.

### AWS and Minio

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

## 4. Set up Environment Variables

In your StoryMapJS directory, copy `env.sh.example` to `env.sh` and edit the
environment variables there to point to your MongoDB, Minio and Google auth.

If you are using *Test Mode then no further editing* is required after copying the file.

Otherwise, replace these variables with the appropriate values:


MongoDB settings:
* AWS and Minio:
 ```bash
 export DB_ENGINE__DEFAULT="mongo"
 export DB_HOST__DEFAULT="localhost"
 export DB_PORT__DEFAULT="27017"
 export DB_NAME__DEFAULT="storymapjs"
 ```

S3 storage settings:
* AWS:
 ```bash
 export AWS_STORAGE_BUCKET_URL="<bucketname>.s3-<region>.amazonaws.com/>"
 export AWS_STORAGE_BUCKET_NAME="<your AWS bucket name goes here>"
 export AWS_STORAGE_BUCKET_KEY="<your AWS bucket key goes here>"
 export AWS_ACCESS_KEY_ID="<your AWS access key goes here>"
 export AWS_SECRET_ACCESS_KEY="<your AWS secret key goes here>" 
 ```
* Minio:
 ```bash
 export AWS_REGION_NAME="us-east-1"
 export AWS_STORAGE_BUCKET_URL="http://localhost:9000/"
 export AWS_STORAGE_BUCKET_NAME="storymapjs"
 export AWS_STORAGE_BUCKET_KEY="local"
 export AWS_ACCESS_KEY_ID="<your minio access key goes here>"
 export AWS_SECRET_ACCESS_KEY="<your minio secret key goes here>"
 ```
Google authentication keys:
* AWS or Minio:
 ```bash
 export GOOGLE_CLIENT_ID="<your google client id goes here>"
 export GOOGLE_CLIENT_SECRET="<your google client secret goes here>"
 ```

note: while test mode did not require any changes the file must still be copied from `env.sh.example` to `env.sh`.

## 5. Run it!

You should now be able to install dependencies and run a local server using:

* Test Mode:

 ```
 pip install -r requirements.txt
 source env.sh
 fab build
 TEST_MODE=on fab serve
 ``` 

* AWS or Minio:

 ```
 pip install -r requirements.txt
 source env.sh
 fab build
 fab serve
 ```

If everything works, you should be able to visit `http://localhost:5000/select/`
and start building a StoryMap!

## 6. Run the Integration Tests

To run a test you do not need to have a server running, additionally the tests will automatically start their server on a different port so it should not matter if you do. Test mode will automatically start the server using Test Mode so no data will be stored and minimal setup is required.

The most consistent way that we've been able to run tests is to manually downgrade Firefox to version 46 and run the tests to run using Firefox as the browser with the following command:

```
fab build
BROWSER=firefox fab test
```

The tests will begin automatically running, do not interact with the windows that appear or the tests may break. At the end, the browsers that the tests opened will automatically close and the results of the tests should be displayed in the terminal.