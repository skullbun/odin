# Configure Git and GitHub

For Git to work properly, we need to let it know who we are so that it can link a local Git user (you) to GitHub. When working on a team, this allows people to see what you have committed and who committed each line of code.

The commands below will configure Git. Be sure to enter your own information inside the quotes (but include the quotation marks!)
```
git config --global user.name "Your Name"
git config --global user.email yourname@example.com
```
For example, if you set your email as private on GitHub, the second command will look something like this:
```
git config --global user.email 123456789+odin@users.noreply.github.com # Remember to use your own private GitHub email here.
```
To verify that things are working properly, enter these commands and verify whether the output matches your name and email address.
```
git config --get user.name
git config --get user.email
``` 
or
``` 
git config --global --list
```
## Create an SSH key

First, we need to see if you have an Ed25519 algorithm SSH key already installed. Type this into the terminal and check the output with the information below:
```
ls ~/.ssh/id_ed25519.pub
```
If a message appears in the console containing the text “No such file or directory”, then you do not yet have an Ed25519 SSH key, and you will need to create one. If no such message has appeared in the console output, you can proceed to step 2.5.

To create a new SSH key, run the following command inside your terminal.

```
ssh-keygen -t ed25519 -C "your.email@example.com"
```
When prompted:
```
Enter file in which to save the key:
```
Press Enter to use the default location:
```
C:\Users\bunny\.ssh\id_ed25519
```
Then choose a passphrase (recommended) or press Enter twice for no passphrase.

Start the SSH agent
```
eval "$(ssh-agent -s)"
```
You should see something like:
```
Agent pid 1234
```
Add the key to the agent
```
ssh-add ~/.ssh/id_ed25519
```
Copy the public key
```
cat ~/.ssh/id_ed25519.pub
```
### Add the key to GitHub
1. Go to GitHub SSH Keys Settings
2. Click New SSH key
3. Give it a title (e.g., "My Windows PC")
4. Paste the public key
5. Click Add SSH key

### Test the connection
```
ssh -T git@github.com
```
The first time you'll see:
```
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
type: yes

If successful, you'll see a message like:
```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```
### Use SSH instead of HTTPS
To set new remote repository:
```
git remote add origin git@github.com:USERNAME/REPOSITORY.git
```
For new clones:
```
git clone git@github.com:USERNAME/REPOSITORY.git
```
If you already have a repository using HTTPS:
```
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```
You can check the current remote with:
```
git remote -v
```
Push to remote repository:
```
git push -u origin main
```