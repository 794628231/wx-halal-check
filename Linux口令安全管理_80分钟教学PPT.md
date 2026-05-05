# Linux操作系统口令安全管理（CentOS 7演示版）
**适用对象：民办本科（信息类/计算机类）**  
**总时长：80分钟（2节课，每节40分钟）**  
**授课方式：讲解 + 终端实操演示 + 课堂问答**

---

## 幻灯片1：课程封面（1分钟）
- 课程名称：Linux操作系统的口令安全管理
- 教学目标：理解口令安全机制，掌握CentOS 7加固方法
- 授课安排：理论40分钟 + 演示40分钟穿插

**讲者备注：**
- 开场提问："123456为什么不安全？"
- 引出口令安全与系统安全、数据安全的关系。

---

## 幻灯片2：学习目标（2分钟）
1. 说出Linux口令存储机制（`/etc/passwd` 与 `/etc/shadow`）
2. 能配置口令复杂度、有效期、登录失败锁定
3. 能通过命令检查账号安全状态
4. 能完成CentOS 7基础口令安全加固

---

## 幻灯片3：课程结构与时间分配（2分钟）
### 第一节（40分钟）
- 口令安全基础与风险（10分钟）
- 口令存储机制（10分钟）
- 复杂度策略配置演示（20分钟）

### 第二节（40分钟）
- 生命周期与老化策略（15分钟）
- 登录失败锁定与解锁（15分钟）
- 检查、总结与练习（10分钟）

---

## 幻灯片4：为什么要做口令安全管理？（4分钟）
- 弱口令容易被爆破（字典攻击、撞库）
- 多人共用账号导致审计困难
- 默认口令、长期不改口令是高风险行为
- 口令安全是等级保护和运维审计的基础要求

**案例引导：**
- "学生实训服务器被暴力登录"场景。

---

## 幻灯片5：Linux账号与口令文件（6分钟）
- `/etc/passwd`：用户基本信息（可读）
- `/etc/shadow`：口令哈希、老化策略（仅root可读）
- 使用哈希而非明文保存口令

**演示命令：**
```bash
cat /etc/passwd | head
sudo cat /etc/shadow | head
ls -l /etc/passwd /etc/shadow
```

**讲解重点：**
- `x` 表示口令信息在 `/etc/shadow` 中。
- `/etc/shadow` 权限通常为 `----------` 或 `-rw-------`（root）。

---

## 幻灯片6：shadow字段速读（4分钟）
`用户名:哈希:上次修改:最小天数:最大天数:警告天数:不活动天数:失效日期:保留`

**示例讲解：**
- 最大天数（max days）决定多久必须改密
- 警告天数（warn days）决定过期前提醒

**演示命令：**
```bash
sudo chage -l student
```

---

## 幻灯片7：CentOS 7口令复杂度机制（5分钟）
- PAM：可插拔认证模块
- 核心模块：`pam_pwquality.so`
- 配置文件：`/etc/security/pwquality.conf`

**复杂度常见指标：**
- 最小长度（minlen）
- 至少包含数字、大写、小写、特殊字符
- 与旧口令差异要求

---

## 幻灯片8：演示1——配置口令复杂度（10分钟）
### 步骤A：查看默认配置
```bash
sudo grep -Ev '^#|^$' /etc/security/pwquality.conf
```

### 步骤B：修改策略
```bash
sudo cp /etc/security/pwquality.conf /etc/security/pwquality.conf.bak
sudo vi /etc/security/pwquality.conf
```
建议值：
```conf
minlen = 10
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
retry = 3
```

### 步骤C：验证策略
```bash
sudo useradd demo1
sudo passwd demo1
```
- 先尝试弱口令（应失败）
- 再输入合规口令（应成功）

---

## 幻灯片9：第一节小结与提问（2分钟）
- 已掌握：口令文件、shadow字段、复杂度配置
- 提问：
  - 为什么shadow不能给普通用户读权限？
  - minlen是否越大越好？

---

## 幻灯片10：口令生命周期管理（5分钟）
- 强制定期改密，降低长期泄露风险
- 关键命令：`chage`
- 全局默认：`/etc/login.defs`

**常用参数：**
- `-M` 最大使用天数
- `-m` 最小修改间隔
- `-W` 过期前警告天数

---

## 幻灯片11：演示2——配置口令过期策略（10分钟）
### 修改单用户策略
```bash
sudo chage -M 90 -m 1 -W 7 demo1
sudo chage -l demo1
```

### 修改系统默认策略（新建用户生效）
```bash
sudo cp /etc/login.defs /etc/login.defs.bak
sudo vi /etc/login.defs
```
建议关注：
```conf
PASS_MAX_DAYS   90
PASS_MIN_DAYS   1
PASS_WARN_AGE   7
```

---

## 幻灯片12：账户锁定与解锁（5分钟）
- 临时锁定账号：`passwd -l 用户名`
- 解锁账号：`passwd -u 用户名`
- 查看锁定状态：`passwd -S 用户名`

**演示命令：**
```bash
sudo passwd -l demo1
sudo passwd -S demo1
sudo passwd -u demo1
sudo passwd -S demo1
```

---

## 幻灯片13：演示3——登录失败锁定（10分钟）
> CentOS 7常见方式：`pam_faillock.so`

### 查看PAM相关配置
```bash
sudo grep faillock /etc/pam.d/password-auth
sudo grep faillock /etc/pam.d/system-auth
```

### 示例策略（课堂说明，不同环境可能已预置）
- 连续失败5次锁定10分钟
- 管理员按需手动清零

### 查看失败记录与解锁
```bash
sudo faillock --user demo1
sudo faillock --user demo1 --reset
```

---

## 幻灯片14：账号安全巡检清单（4分钟）
- 是否存在空口令账号
- 是否存在长期不过期口令
- 是否存在共享账号
- 是否配置复杂度与失败锁定

**巡检命令示例：**
```bash
sudo awk -F: '($2=="" ){print $1}' /etc/shadow
sudo chage -l demo1
sudo faillock --user demo1
```

---

## 幻灯片15：课堂练习（4分钟）
### 任务
1. 新建用户 `stu01`
2. 设置符合复杂度的口令
3. 配置其90天过期、提前7天提醒
4. 锁定后再解锁，截图关键命令输出

### 参考命令
```bash
sudo useradd stu01
sudo passwd stu01
sudo chage -M 90 -W 7 stu01
sudo passwd -l stu01
sudo passwd -u stu01
```

---

## 幻灯片16：总结与课后作业（2分钟）
- 口令安全三件事：**复杂度 + 生命周期 + 登录防爆破**
- 课后作业：
  1. 在个人虚拟机完成一套口令安全基线配置
  2. 输出配置截图与命令说明
  3. 思考：口令之外还能用哪些认证方式（如SSH密钥、多因素）

---

# 附录A：80分钟授课脚本（教师提词版）
## 第一节（0-40分钟）
- 0-5：引入风险案例与学习目标
- 5-15：`passwd/shadow`机制讲解
- 15-25：`pwquality`策略说明
- 25-38：现场配置复杂度并验证
- 38-40：小结提问

## 第二节（40-80分钟）
- 40-50：口令过期与`chage`
- 50-65：账号锁定、失败锁定`faillock`
- 65-75：巡检与练习
- 75-80：总结与作业布置

---

# 附录B：演示注意事项
- 建议使用快照后的CentOS 7虚拟机进行演示。
- 演示账号建议使用临时账号（如`demo1`），避免影响真实业务账号。
- 每次改配置前先备份原文件。
- 如果课堂机器缺少某些PAM模块，先说明版本差异。
