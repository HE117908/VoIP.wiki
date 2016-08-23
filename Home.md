# Mettre en place un service VoIP


* installer asterisk
> `apt-get install asterisk asterisk-config asterisk-core-sounds-fr `

* configurer les utilisateurs dans sip.conf
> `nano /etc/asterisk/sip.conf`

* configurer le plan d'appel dans extensions.conf
> `nano /etc/asterisk/extensions.conf`

* configurer les boites mails dans voicemail.conf
> `nano /etc/asterisk/voicemail.conf`


* reload le service après chaque modification pour les enregistrer et les appliquer

accéder à la console asterisk:
> `asterisk -vvvvvvr`

Dans la console asterisk
  > `core reload`

* Pour vérifier les utilisateurs connecter et la configuration, tapper dans la console asterisk

> `sip show peers`