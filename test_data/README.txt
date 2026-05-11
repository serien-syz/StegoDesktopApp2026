StegoDesktopApp 测试数据说明

1. 本目录用于手工测试程序，不影响正式运行。
2. plaintext\ 下提供了几份可直接选择的明文秘密文件。
3. certs\ 下放了一份测试用证书和密钥副本，便于集中浏览和选择。
4. 程序默认仍优先读取主目录下 certs\ 中的文件；test_data\certs\ 主要用于方便测试时统一查找。

推荐自发自收测试步骤：
1. 启动 StegoDesktopApp.exe
2. 在“数据处理”页选择 plaintext\secret_short.txt 或 plaintext\secret_long.txt
3. 点击“生成 SM2 密钥对”
4. 点击“执行加密”
5. 在“接收端”页使用 127.0.0.1 和一个空闲端口，例如 9443
6. TLS 证书、TLS 私钥、SM2 私钥可直接使用默认值，也可手动选择 test_data\certs\ 下对应文件
7. 点击“开始监听”
8. 在“发送端”页填写 127.0.0.1 和同一端口，秘密数据文件选择刚刚生成的加密结果
9. 点击“开始发送”
10. 等待“接收成功”提示后，在“数据处理”页点击“执行解密”

目录说明：
- plaintext\secret_short.txt：短文本，适合快速验证基本链路
- plaintext\secret_medium.txt：中等长度文本，适合一般测试
- plaintext\secret_long.txt：长文本，适合观察多包传输和接收结果
- certs\：测试用证书与密钥副本
