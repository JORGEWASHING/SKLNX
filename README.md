# SKLNX

**exp2** 
mkdir project
cd project
echo "linux practical" > data.txt
cat data.txt
cp data.txt backup.txt
ls -l
**exp 3**
touch shree.txt |chmod 760 shree.txt |ls -l shree.txt
**exp4**
ps -ef |top |**ps -ef | grep firefox** |kill 9798
free -h|uptime
**exp5**
nano numcheck.sh
"(echo "Enter a number:"
read num

# Check the condition using if-elif-else
if [ "$num" -gt 0 ]; then
    echo "The number is positive (+ve)."
elif [ "$num" -lt 0 ]; then
    echo "The number is negative (-ve)."
else
    echo "The number is zero."
fi)"
chmod +x numcheck.sh
./numcheck.sh
**exp7**
ip addr
ping -c 4 google.com
netstat -tuln
**exp9/10**
sudo apt update |sudo apt insatll apache2 -y
sudo systemctl start apache2 |sudo systemctl enable apache2
sudo systemctl status apache2 |ip addr
sudo nano /var/www/html/index.html
welcome to server 
sudo systemctl restart apache2
first deployed one
**exp11**
sudo apt update |sudo apt insatll bind9 bind9utils bind9-doc -y |sudo systemctl start bind9
sudo systemctl enable bind9 |sudo systemctl status bind9 |nslookup google.com
**exp12**
sudo apt update
sudo apt insatll vsftpd |sudo systemctl start vsftpd |sudo systemctl enable vsftpd
sudo systemctl status vsftpd |ftp localhost
