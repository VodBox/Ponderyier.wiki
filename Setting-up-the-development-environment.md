Ponderyier runs on Node.js.

If you are unfamiliar with Node.js, or are having issues getting the Ponderyier to work, this page may be of use to you.

# Running on Ubuntu
(Verified working on Ubuntu 16.04 and 16.10, including bash on Ubuntu on Windows)

* install nodejs (see https://nodejs.org/en/download/package-manager/)
```
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
```
* install build tools and python for building npm dependencies correctly
```
sudo apt-get install -y build-essential
sudo apt-get install -y python
```
* install git
```
sudo apt-get install -y git
```
* clone repository from github
```
git clone https://github.com/VodBox/Ponderyier.git
```
* get and install project dependencies
```
cd <project directory>
npm install
```
* run the app
```
node index.js
```
At this point, you should get errors saying "No such file or directory" - if this is the case, you have correctly installed the development environment, and can progress to setting up the bot's configuration such as username and channel.