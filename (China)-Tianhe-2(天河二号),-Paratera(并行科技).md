## 如何申请开通独立的SSHv2直连服务

1. 用户向 aiida@paratera.com 发送邮件，申请开通并行超算云资源。需要提供‘姓名’，‘手机’，‘邮箱’，‘学校/单位‘，’学院/部门‘。
2. 并行客服受到邮件申请后，为用户开通SSHv2协议直连所需的’IP地址‘，’用户‘，以及’密钥文件‘。以邮件的方式发送给用户。
3. 依照AiiDA手册，按常规方式配置AiiDA使用并行科技提供的计算资源。

#### 注意事项

- 在配置并行科技的资源为计算资源时，通常需要关闭’login-shell'选项，否则远端机器的信息打印指令会混淆本地对远端消息的处理。同时，请确保登陆用户的配置文件中（`~/.bashrc` 或 `~/.bash_profile`）没有额外消息的打印。

## How to apply for direct SSHv2 connection service

1. Sending e-mail to aiida@paratera.com with 'name', 'phone number', 'email', 'affiliation', 'department' and ask for the paratera cloud service.
2. After receiving the application from the user and verified, 'ip address', 'user name' and 'private key' will be send back to user for directly connect to remote computer by SSHv2 protocol.
3. Configure the AiiDA locally according to AiiDA documentation regularly.

#### Note

- Remember to turn 'use-login-shell' off when configuring the remote computer, and do not `echo` any message in the profile files(`~/.bashrc` and `~/.bash_profile`) in remote account. Otherwise, you will get spurious outputs which are not expected.

