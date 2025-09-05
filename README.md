# DingtalkCalDAVClient
简易版钉钉的CalDAV客户端，仅支持拉取日程数据，不支持写入数据。


> 在[dot_calendar](https://github.com/wanyaxing/dot_calendar)这个项目中有相关应用哦。

## 获取钉钉的授权码
> 以Mac版举例
1. 打开钉钉，进入日历，进入「日历设置」，选择「同步-同步到其他日历」
   ![](./docs/dingtalk_calendar_setting.png)
2. 选择「其他设备」，并「获取CalDAV账号」
   ![](./docs/dingtalk_calendar_dalcal.png)
3. 复制「账号」和「密码」，用于后续的授权
   
## 使用方法
```php
require __DIR__.'/lib/DingtalkCalDAVClient.php';

$client = new DingtalkCalDAVClient('u_wnkxxxx','pwdxxxxx');

$events = $client->getAllEvents(
    date('Y-m-d H:i:s',strtotime('-2 hours')), // 开始时间
    date('Y-m-d 00:00:00',strtotime('+2 days'))  // 结束时间
);
// 即可获得今天明天的相关事件数据
print_r($events);
$client->close();
```


注：本项目部分内容由AI生成。
