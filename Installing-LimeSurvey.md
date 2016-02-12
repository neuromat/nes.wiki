1. Instalação dos pacotes necessários:

    sudo apt-get install apache2 postgresql php5 php5-pgsql php5-gd php5-imap

    sudo php5enmod imap 

    sudo service apache2 restart 

1. Baixar e descompactar o LimeSurvey. Verificar a última versão estável em: https://www.limesurvey.org/downloads/category/25-latest-stable-release


    cd /var/www

    sudo wget http://ver_link_da_ultima_versão! 

    sudo mv `nomelimesurveytargz`  `nomesurvey.tar.gz`

    sudo tar xzvf limesurvey_última_versão.tar.gz

    sudo rm limesurvey_última_versão.tar.gz


3. Alterar dono e grupo do diretório limesurvey


    sudo chown -R www-data:www-data limesurvey/

 

4. Alterar permissões de diretórios


    sudo chmod -R o-rwx limesurvey/

    sudo chmod -R 770 limesurvey/application/config/

    sudo chmod -R 770 limesurvey/upload/

    sudo chmod -R 770 limesurvey/tmp/


5. Criar o usuário que irá administrar a base de dados (este usuário é diferente de um usuário do sistema operacional). Na criação do usuário, após digitar a senha, aparecerão algumas perguntas referentes a permissão deste novo usuário. Você pode responder não (n) para todas.


    sudo su - postgres

    $ createuser nome_usuario --pwprompt --encrypted

    $Digite a senha para a nova role: 

    $Digite-a novamente: 

    $A nova role poderá criar um super-usuário? (s/n) n

    $A nova role poderá criar bancos de dados? (s/n) n

    $A nova role poderá criar novas roles? (s/n) n


6. Criar o banco de dados que será utilizado pelo limesurvey. Utilizar o usuário criado na etapa anterior como dono deste novo banco (destaque em azul para o nome do usuário).


    $ createdb nome_do_baco_de_dados --owner=nome_usuario

    $ exit

7. Atualizar settings_local.py

    Editar o arquivo settings_local.py e atualizar os settings relativos a LimeSurvey, conforme [[Local Settings File|Installation#local-settings-file]], com as informações de usuário e senha criados acima.


7. Configuração do apache


    cd /etc/apache2/sites-available/

    sudo nano limesurvey.conf

Edite o arquivo limesurvey para que fique da seguinte forma:



    <VirtualHost *:80>

	ServerAdmin seu_email@example.br


	DocumentRoot /var/www/limesurvey

	<Directory />

		Options FollowSymLinks

		AllowOverride None

	</Directory>

	<Directory /var/www/limesurvey>

		Options Indexes FollowSymLinks MultiViews

		AllowOverride None

		Order allow,deny

		allow from all

		AcceptPathInfo On

	</Directory>

	ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/

	<Directory "/usr/lib/cgi-bin">

		AllowOverride None

		Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch

		Order allow,deny

		Allow from all

	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/limesurvey-error.log

	# Possible values include: debug, info, notice, warn, error, crit,

	# alert, emerg.

	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/limesurvey-access.log combined

    </VirtualHost>




8. Ativar a nova página, desativar a página default e recarregar o Apache.


    sudo a2ensite limesurvey

    sudo a2dissite default

    sudo service apache2 reload


9. Configuração via web


    Usando um navegador, acesse o servidor usando o endereço IP da máquina ou o nome dela e complete a instalação conforme mostra a seguinte página: 


    http://manual.limesurvey.org/Installation_procedure_for_limesurvey_2.0 


10. Integração entre LimeSurvey e NES

    Neste momento, o LimeSurvey deve estar funcionando. A última etapa da instalação deve ser a configuração do LimeSurvey para funcionar com o NES. Veja a seção [[Guidelines to Integrate NES and LimeSurvey]]] para detalhes.


##############

Etapas para a realização da migração de um servidor para outro:

https://manual.limesurvey.org/Transferring_an_installation 