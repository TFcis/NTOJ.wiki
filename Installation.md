## Download

`git clone https://github.com/Tfcis/NTOJ`

## Installation Configuration

Please create a `.env` file in the `scripts` directory.  
Refer to the example file at `scripts/.env.example`.
The `.env` file should look like this:
```bash
INSTALL_DIR=/srv # Installation directory
DB_NAME=ntoj
DB_USERNAME=ntoj
DB_PASSWORD=DB_PASSWORD
UNLOCK_PASSWORD=UNLOCK_PASSWORD
# Admin account details
ADMIN_NAME=admin 
ADMIN_MAIL=admin@admin
ADMIN_PASSWORD=admin1234  # The password must be more than eight characters long and include both letters (in any case) and numbers.
SITE_TITLE="TOJ"
```

## Installation

```bash
cd scripts
# Set parameters
./install.sh
```

## Start NTOJ

```
cd your_install_dir/ntoj
./runserver.sh # You can use tmux or similar tools
```

The default port is set to 8080. You can modify the port settings in `ntoj.conf`(`/etc/nginx/conf.d/ntoj.conf`)
 or configure a Web Proxy.