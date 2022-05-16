# GORM

## update
https://gorm.io/docs/update.html

```
// code
updateRes := session.Model(&unit).Where("status = ?", old_status).Update("status", unit.Status)

// log
NOTICE: 2022-05-16 16:56:43.93239879 MySQL appname[vm-manager] uri[vm_unit] service[mysql] req_len[109] res_len[0] errno[0] retry[0/0] cost[1.052] api[vm_unit] log_type[E_SUM] logid[3599249718] caller[MySQL] method[Exec] protocol[mysql] balance[Random] user_ip[192.168.232.21] local_ip[192.168.236.15] idc[test] remote_ip[192.168.232.21:3306] remote_idc[default] remote_host[] uniqid[] talk[1.043] connect[0.009] write[0] read[1.043] pack[0] unpack[0] req_start_time[1652691403931] talk_start_time[1652691403931] errmsg[nil] dnslookup[0] reuse[1] sql[/* {"log_id":"3599249718","xdb_comment":"1"} */ UPDATE `vm_unit` SET `status`=? WHERE status = ? AND `id` = ?] sql_args[["SERVING","NEW",1]] message[]
```