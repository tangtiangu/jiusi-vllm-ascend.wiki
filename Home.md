relay_calw源码编译：
1. 先fork&clone两个仓relay-claw和jiuwenclaw到本地
	relay-claw主仓： https://gitcode.com/openJiuwen/relay-claw 分支:main
	jiuwenclaw主仓： https://gitcode.com/openJiuwen/jiuwenclaw 分支:enterprise_dev
2、cd到jiuwenclaw目录内，并执行uv sync
3、cd到relay-claw目录下内
4、设置环境变量OFFICE_CLAW_RELAYCLAW_APP_DIR为本地jiuwenclaw路径；
	比如powershell下为： $env:OFFICE_CLAW_RELAYCLAW_APP_DIR = "E:\01 code\jiuwenclaw"
5、pnpm install
6、pnpm build
7、pnpm start:direct --memory
8、浏览器访问 http://127.0.0.1:3003