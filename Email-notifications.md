Pinboard can send e-mail messages for pages with HTTP status code 5xx.

    notification:
        enable: true
        sender: noreply@example.com
        global_email: my_email@example.com
        list:
            - { hosts: '.*example\.com', email: [admin@example.com, my_email@example.com] }
            - { hosts: '.*forum\.example\.(com|org)', email: moderator@example.com }

If section `notification` is not specified, notification will not be sent.

Parameter `enable` switch on and off notification sending.

Parameter `sender` - this email address will be used as the sender of notifications.

Parameter `global_email` defines email for all error status messages. If the parameter is not specified, will use only emails listed below.

In section `list` you can list the correspondence between the sites and email. If the error occurs at a site that equal to regexp expression `hosts`, notification will be sent to `email`. You can define multiple emails for one site.

## Sending transport

By default all email sended throw `mail()` function. You can define sending throw SMTP server.

    smtp:
        server: localhost
        port: 25
        username: username@example.com
        password: my_password
        encryption: null
        auth_mode: null

In section `smtp` you can define parameters of your smtp server - server adress, port, username, password, encryption type (null, ssl, tls), authentication mode.
