1. Run `./influxdb-install.sh` script from the repository
2. When the first text editor comes up, find `# auth-enabled = false` and change it to `auth-enabled = true`
3. When the influx shell comes up, type `CREATE USER "influx" WITH PASSWORD 'influx_pass' WITH ALL PRIVILEGES` then type `exit`
4. When the next text editor comes up, find `# username = telegraf` and change it to `username = "influx"`
5. Change the password line to `password = "influx_pass"`
6. Open port 3000 as an incoming TCP rule on the EC2 security group
7. You can access Grafana using <DNS for EC2>:3000/login