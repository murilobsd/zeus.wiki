# Configuração do E-mail

Vá até ao seu "config.py" que se encontra dentro da pasta com o nome de seu projeto.

Lá você encontrará as seguintes linhas de configuração de e-mail:

```
# Configured Email
self.DEFAULT_MAIL_SENDER = 'No-Reply < no-reply@lab804.com.br >'
self.MAIL_SERVER = 'mail.lab804.com.br'
self.MAIL_PORT = 587
self.MAIL_USE_SSL = False
self.MAIL_USE_TLS = True
self.MAIL_USERNAME = 'no-reply@lab804.com.br
self.MAIL_PASSWORD = ''
```

Segue em ordem o que cada linha faz:
* Cabeçalho do e-mail
* Servidor de Email (Se for o caso, utilize o IP)
* Porta do SMTP
* Se teu servidor utiliza SSL
* Se teu servidor utiliza TLS
* Usuario de Login
* Senha do E-mail



```
self.SECURITY_LOGIN_WITHOUT_CONFIRMATION = True
self.SECURITY_CONFIRMABLE = False
self.SECURITY_REGISTERABLE = True
self.SECURITY_RECOVERABLE = True
self.SECURITY_TRACKABLE = True
self.SECURITY_CHANGEABLE = True
self.SECURITY_SEND_REGISTER_EMAIL = False
```


