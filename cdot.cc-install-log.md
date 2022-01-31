```
sudo bash
apt-get update
apt-get upgrade -y

apt-get install -y git-core redis gunicorn nginx

# Users and source code

SYSTEM_CDOT_USER=cdot
CDOT_REST_INSTALL_DIR=/opt/cdot_rest

id -u ${SYSTEM_CDOT_USER} &>/dev/null || useradd ${SYSTEM_CDOT_USER} --create-home
mkdir -p ${CDOT_REST_INSTALL_DIR}
chown ${SYSTEM_CDOT_USER} ${CDOT_REST_INSTALL_DIR}
chgrp ${SYSTEM_CDOT_USER} ${CDOT_REST_INSTALL_DIR}

cd ${CDOT_REST_INSTALL_DIR}
if [ ! -e ${CDOT_REST_INSTALL_DIR}/.git ]; then
    # Keep files owned by cdot user
    su ${SYSTEM_VARIANTGRID_USER} -c 'git clone https://github.com/sacgf/cdot_rest.git .'
fi

# Install Python libraries


```