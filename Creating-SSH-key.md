#### 1. Before proceeding, you can check your existing SSH keys if they exist.
`ls -al ~/.ssh`

<sup>NOTE: There are mostly .pub file. and check whether you have a .ssh folder. If no, create one.</sup>

#### 2. Open Git Bash, not other terminal. If you don't have, then [install it](https://www.git-scm.com/downloads). 

#### 3. Generate a SSH key by replacing it with your GitHub email.
`ssh-keygen -t ed25519 -C your GitHub email`

##### If the above ed25519 algorithm can't be used, use the RSA algorithm.
`ssh-keygen -t rsa -b 4096 -C your GitHub email`

#### 4. It will prompt you: 
`Enter a file in which to save the key:`

##### Retype the file path provided and replace the SSH keyname with whichever you like.
id_`random keyname`

<sup>NOTE: Need to start with id_</sup>

#### 5. Set your password once and confirm it again.

<sup>NOTE: You can't see the password but it is written and recorded.</sup>

#### 6. Start ssh-agent manually.
`eval "$(ssh-agent -s)"`

##### It will return your agent pid. It may differ from devices.
`Agent pid 59566`

#### 7. Add your SSH private key to the agent and replace the id with what you inputted in Step 4.
`ssh-add ~/.ssh/id_"random keyname"`

#### 8. Copy the SSH public key to your clipboard.
`clip < ./.ssh/id_"random keyname".pub`

#### 9. Open your GitHub and go to "Profile" -> "Setting".

#### 10. Click "SSH and GPG keys" -> "New SSH key" / "Add SSH key".

#### 11. Set any title, leave the key type as "Authentication Key", paste in the SSH public key.
<sup>NOTE: Remove any whitespaces or empty rows.</sup>
<sup>NOTE: Your public SSH key should begin with the algorithm name and ends with your email address.</sup>

#### 12. Press "Add SSH key" and your first SSH key is created.

#### 13. Test your SSH key connection using:
`ssh -T git@github.com`

<sup>NOTE: Enter 'yes' if it is your first time.</sup>