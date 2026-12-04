# 老厂房共享除尘的分支实况与磨削窗口

## 现场资料

branches 标示主机共用和最低合成流量。wire 的 total 只是一组实测总量，limit 是风门状态，flow 是支路实测。jobs 的 cleanup 在工作后仍须保留流量。field 的 isolated 和 reopened 是现场旁路物理确认。

work 的 unloaded 才能允许原台在完成清理后安排下一件，moved 是实际到新的独立工位。允许迁移的任务若真已装台，须能清楚保留实际持有的物件。

## 终端联调

使用 Node.js 24。现场资料为合成数据，多个本机设备进程可用不同的 JSON 来件运行。默认端口由系统分配，启动时输出 port，可在资料路径后另传端口。

    node tools/device.mjs inputs.json
    npm test

以 GET /feed 读取来件，stream 是文件的顶层数组名。offset 表示已读条数，limit 表示本页上限，本机返回 stream、records、next、end。重复读取同一偏移会得到相同来件，偏移不代表业务时刻或设备序号。

向 POST /inbox 发送包含 id、payload 的 JSON 对象，可看到程序原样记录所收到的来件，并返回 HTTP 202 和同一 id。收讫只证明报文进入设备端，业务动作与外部物证由对应的来件确认。

## 下一次办理的合成资料

handover-scenario.json 中 before 是共用前序。每次单独选一组后续，和已有历史资料分开回放。at 为同一合成时钟。同一现场清理车只在一个岗位实做。两个岗位对同一时窗各有已确认的工作承诺，只有实地关停或由当事岗位接受迁移才能让原收尾不再占清理队。台上实持料必须可独立追踪。
