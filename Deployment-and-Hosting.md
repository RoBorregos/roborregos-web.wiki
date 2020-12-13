This repository is deployed using [Deployhq](https://www.deployhq.com/), having Master as the default branch to deploy.

The pipeline created uses webhooks to automatically deploy with each Master merge, building the application with yarn and then sending the repository's files through FTP.