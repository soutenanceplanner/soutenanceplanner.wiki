Welcome to the soutenanceplanner wiki!


Install npm : 

`echo 'export PATH=$HOME/local/bin:$PATH' >> ~/.bashrc\n
. ~/.bashrc\n
mkdir ~/local\n
mkdir ~/node-latest-install\n
cd ~/node-latest-install\n
curl http://nodejs.org/dist/node-latest.tar.gz | tar xz --strip-components=1\n
./configure --prefix=~/local\n
make install # ok, fine, this step probably takes more than 30 seconds...\n
curl https://www.npmjs.org/install.sh | sh`\n