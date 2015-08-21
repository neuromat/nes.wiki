To update to a new version of NES, we suggest the following steps:

Download the new version from GitHub, using the desired release tag, in a new folder near the folder where NES is currently installed:
    git clone 
clonar o NES pela tag de release na pasta /var/lib/nes-vXXX 
git checkout -b vX.X.X vX.X.X
Copiar settings_local.py e o wsgi.py da versão antiga para a nova
Renomear pasta do código antigo para nes-vYYY, para ficar guardada como backup, e  renomear a pasta nes-vXXX para nes
Criar base nes_vXXX no INDC com os dados da base nesYYY
./manage.py syncdb
./manage.py migrate