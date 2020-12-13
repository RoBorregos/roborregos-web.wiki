This repository is deployed using [Deployhq](https://www.deployhq.com/), having _Master_ as the default branch to deploy.

The pipeline created uses webhooks to automatically deploy with each Master merge, building the application with yarn and then sending the repository's files through FTP.

For more information on how we've created the deployment pipeline, you can check this [document](https://docs.google.com/document/d/17HcpnaBUxpUZXTq5EqXNo6httk4V1eSUEoQbv1raHfA/edit?usp=sharing).