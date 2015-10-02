# How to Install ViSH Editor with Apache

 1. <a href="#requirements">Previous requirements </a>
     1. <a href="#sshkeys">Generate SSH keys for GitHub</a>
 2. <a href="#development_install">Installation for development</a>
     1. <a href="#apache">Configure Apache</a>

**********************************************************************

## <a name="requirements">Previous requirements</a>

* A computer with:
  * **Ubuntu 14.04**
  * Apache  
  * Internet connection  

Install **git**:  

```bash
sudo apt-get install git-core
```

## <a name="sshkeys">Generate SSH keys for GitHub</a>  

To access to GitHub repositories via git you need to generate public and private keys. If you have already generated SSH keys for Github, you can skip this step.   
To generate the ssh keys, you can follow the [official github guide](https://help.github.com/articles/generating-ssh-keys/).  


&nbsp;  


## <a name="development_install">Installation for development</a>

First off, you have to download the source code from git.  
Go to your workspace folder and execute the following command to clone the ViSH Editor repository:  

```bash
git clone git@github.com:ging/vish_editor.git
```  

Then, copy the /configuration/configuration_example.js file to /configuration/configuration.js and fill all the configuration values.  

```bash
cd /vish_editor
cp /configuration/configuration_example.js /configuration/configuration.js
```  


## <a name="apache">Configure Apache</a>
Edit the file in /etc/apache2/sites-enabled (for example: /etc/apache2/sites-enabled/000-default.conf)
If that file does not exists, create a symbolic link to sites-available:
```bash
cd /etc/apache2/sites-enabled/
sudo ln -s ../sites-available/000-default.conf 000-default.conf
```

In that file add the following lines, 
replacing #{vish_editor_folder} with the absolute path of your document root, for example /home/user/vish_editor/

```bash
	DocumentRoot #{vish_editor_folder}
	<Directory />
		Options FollowSymLinks
		AllowOverride None
		Require all granted
	</Directory>
	<Directory #{vish_editor_folder}/>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride None
		Order allow,deny
		allow from all
	</Directory>
```

Finally, restart apache.

```bash
sudo /etc/init.d/apache2 restart
```