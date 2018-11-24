# Web App Installation Guide
## Installing **colleger** Web App with Firebase Hosting
First, clone this repository and navigate to `main` directory and install the dependencies with `npm`
```bash
git clone https://github.com/KEEN-VC/colleger.git
cd colleger/App/main
npm install
```
## Setup Firebase
Firebase is used as the backend of **colleger**. We use services from firebase like *firestore*, *storage*, *cloud function* and *firebase hosting*.<br>
**NB:** 
* It's optional to use firebase *hosting* and *cloud function* if you decide to host both the server and client application of **colleger** on any other infrastructure. To replace firebase *hosting* and *cloud function*, refer to [this guide]().<br>
* If you haven't set up your firebase project, refer to [this guide]()
* Go to Project Overview, and click the (<>) button to get started with the web, then copy the information as you seen below:
```json
{
    "apiKey": "sample_key",
    "authDomain": "sample_domain",
    "databaseURL": "sample_url",
    "projectId": "sample_project_id",
    "storageBucket": "sample_bucket_name",
    "messagingSenderId": "sample_id"
}
```
* Install firebase-cli tool and login to your account from terminal
```bash
npm install -g firebase-tools
cd colleger/App
# you can switch account by issuing `fireabse logout` first
##### HERE: firebase login
```
* Initalize this web app project to your fireabse project
```bash
firebase init
```
