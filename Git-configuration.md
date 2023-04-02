# How to setup new remote git repository and push data

## macOS

1. Generate ssh key:

Open Terminal.app and generate private and public keys `ssh-keygen -t ed25519 -f ~/Downloads/fsnotes -N ''` fsnotes and fsnotes.pub

2. Create new repository https://github.com/new. 
3. Open repository settings and add key https://github.com/username/test-repository/settings.  
 
3.1. Copy fsnotes.pub content and paste in Deploy keys -> Add deploy keys.  
3.2. Check "Allow write access".

4. Setup app.

Open projects settings, i.e right click on iCloud Drive -> Show Options:  

<img width="343" alt="92adbb44-880d-4067-a1df-c8f4b9b5adc2" src="https://user-images.githubusercontent.com/1089917/229375087-8b73f06e-4a00-46bb-88d2-de72d440cded.png"><br>

4.1. Select private key (fsnotes)  
4.2. Copy repository url and paste to origin field `git@github.com:username/test-repository.git`.  

<img width="593" alt="2433edd8-e4b2-4f99-85a0-d62ccfc7626a" src="https://user-images.githubusercontent.com/1089917/229375102-28ccdc75-d3e9-496c-b475-c5b219ac3689.png">  

5. Press Clone/push button.  
6. Verify https://github.com/username/test-repository/