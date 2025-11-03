# 🛡️ Snort Real-Life Setup Guide for Ubuntu

Snort একটি শক্তিশালী Intrusion Detection and Prevention System (IDS/IPS)। এই গাইডলাইন অনুসরণ করলে আপনি Ubuntu মেশিনে Snort-এর একটি professional-grade setup তৈরি করতে পারবেন।

---

## 🚀 System Requirements
- Ubuntu 20.04/22.04 LTS  
- Root/Sudo অ্যাক্সেস  
- Minimum 2GB RAM (4GB recommended)  
- At least 10GB free disk space  
- Network Interface Card (NIC)

---

## ⚙️ ধাপ ১: সিস্টেম আপডেট করা
```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

---

## 🧩 ধাপ ২: প্রয়োজনীয় প্যাকেজ ইন্সটল করা
```bash
sudo apt install -y build-essential libpcap-dev libpcre3-dev libdumbnet-dev bison flex zlib1g-dev liblzma-dev openssl libssl-dev libnghttp2-dev libluajit-5.1-dev autoconf libtool pkg-config
```

---

## 📦 ধাপ ৩: Snort ডিপেন্ডেন্সি ইন্সটল করা

### DAQ (Data Acquisition Library)
```bash
cd /opt
sudo wget https://www.snort.org/downloads/snort/daq-2.0.7.tar.gz
sudo tar -xvzf daq-2.0.7.tar.gz
cd daq-2.0.7
sudo ./configure
sudo make
sudo make install
```

### Snort Installation
```bash
cd /opt
sudo wget https://www.snort.org/downloads/snort/snort-2.9.20.tar.gz
sudo tar -xvzf snort-2.9.20.tar.gz
cd snort-2.9.20
sudo ./configure --enable-sourcefire
sudo make
sudo make install
```

---

## 📁 ধাপ ৪: Snort ডিরেক্টরি সেটআপ
```bash
sudo ldconfig
sudo mkdir -p /etc/snort/rules /etc/snort/preproc_rules /etc/snort/so_rules /var/log/snort /usr/local/lib/snort_dynamicrules
sudo cp /opt/snort-2.9.20/etc/*.conf* /etc/snort/
sudo cp /opt/snort-2.9.20/etc/*.map /etc/snort/
```

---

## 🌐 ধাপ ৫: নেটওয়ার্ক ইন্টারফেস কনফিগার করা
```bash
ip addr show
sudo ip link set ens33 promisc on
ip link show ens33
```

*Note: `ens33` আপনার interface অনুযায়ী পরিবর্তন করুন।*

---

## 🧾 ধাপ ৬: Snort কনফিগারেশন ফাইল এডিট করা
```bash
sudo nano /etc/snort/snort.conf
```
নিচের লাইনগুলো পরিবর্তন করুন:
```bash
ipvar HOME_NET 192.168.1.0/24
ipvar EXTERNAL_NET !$HOME_NET
var RULE_PATH /etc/snort/rules
var SO_RULE_PATH /etc/snort/so_rules
var PREPROC_RULE_PATH /etc/snort/preproc_rules
var WHITE_LIST_PATH /etc/snort/rules
var BLACK_LIST_PATH /etc/snort/rules
include $RULE_PATH/local.rules
```

---

## ✍️ ধাপ ৭: কাস্টম রুলস তৈরি করা
```bash
sudo nano /etc/snort/rules/local.rules
```
```bash
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"SSH Bruteforce Attempt"; flags:S; threshold:type threshold, track by_src, count 5, seconds 60; sid:1000002; rev:1;)
alert tcp $EXTERNAL_NET any -> $HOME_NET 80 (msg:"Possible SQL Injection Attack"; content:"union"; nocase; http_uri; sid:1000003; rev:1;)
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"Port Scan Attempt"; flags:S; detection_filter:track by_src, count 10, seconds 10; sid:1000004; rev:1;)
```

---

## ✅ ধাপ ৮: কনফিগারেশন ভ্যালিডেশন
```bash
sudo snort -T -c /etc/snort/snort.conf -i ens33
```

**সফল হলে দেখাবে:**
```
Snort successfully validated the configuration!
```

---

## 🧠 ধাপ ৯: Snort সার্ভিস হিসেবে রান করা
```bash
sudo nano /etc/systemd/system/snort.service
```
```ini
[Unit]
Description=Snort NIDS Daemon
After=syslog.target network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/snort -q -u snort -g snort -c /etc/snort/snort.conf -i ens33 -D
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Snort ইউজার তৈরি ও পারমিশন দিন:
```bash
sudo groupadd snort
sudo useradd snort -r -s /sbin/nologin -c SNORT_IDS -g snort
sudo chmod -R 5775 /etc/snort /var/log/snort /usr/local/lib/snort_dynamicrules
sudo chown -R snort:snort /etc/snort /var/log/snort /usr/local/lib/snort_dynamicrules
```

---

## ▶️ ধাপ ১০: Snort চালু করা
```bash
sudo systemctl daemon-reload
sudo systemctl enable snort
sudo systemctl start snort
sudo systemctl status snort
```

---

## 🔍 ধাপ ১১: টেস্টিং এবং মনিটরিং
```bash
sudo tail -f /var/log/snort/alert
ping <ubuntu_machine_ip>
nmap -sS <ubuntu_machine_ip>
sudo snort -A console -q -u snort -g snort -c /etc/snort/snort.conf -i ens33
```

---

## 🕒 ধাপ ১২: অটোমেটেড আপডেট (Optional)
```bash
sudo crontab -e
```
```bash
0 2 * * * /opt/snort-2.9.20/bin/pulledpork.pl -c /etc/snort/pulledpork.conf -iS -T -H
```

---

## 🧩 Real-Life Use Cases

### ১️⃣ Network Intrusion Detection
```bash
alert tcp any any -> $HOME_NET 21 (msg:"FTP Login Attempt"; content:"USER"; sid:1000005;)
```

### ২️⃣ Malware Traffic Detection
```bash
alert ip [193.161.193.99,194.147.140.0/24] any -> $HOME_NET any (msg:"Known Malicious IP"; sid:1000006;)
```

### ৩️⃣ DDoS Protection
```bash
alert udp $EXTERNAL_NET any -> $HOME_NET 53 (msg:"DNS Flood Attack"; threshold:type both, track by_dst, count 100, seconds 10; sid:1000007;)
```

---

## 🛠️ Troubleshooting
| সমস্যা | সমাধান |
|--------|----------|
| Permission Error | `sudo chown -R snort:snort /var/log/snort` |
| Interface Not Found | `ip link show` দিয়ে সঠিক interface দেখুন |
| Configuration Error | `sudo snort -T -c /etc/snort/snort.conf` |
| Rules Not Loading | `sudo snort -c /etc/snort/snort.conf --dump-dynamic-rules` |

---

**Author:** Hasan Md Atique 🧠  
**Version:** 1.0  
**License:** MIT  
