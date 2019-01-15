1. Generate a key pair: `ssh-keygen`
    - For now, leave the file name as is
    - Press enter for the password
    - Press enter again
2. Send the public key (id_rsa.pub) to [Nam](mailto:nam_tran@gwu.edu) and he will add you to the authorised list
3. Download an OTP Authenticator like Google Authenticator
4. Scan the QR Code from [this link](http://www.google.com/chart?chs=200x200&chld=M|0&cht=qr&chl=otpauth://totp/ubuntu@ip-172-31-95-134%3Fsecret%3D7VZICP2I2RZDF7N6) or manually enter the following
    - Secret Key: `7VZICP2I2RZDF7N6`
    - Verification Code: `130503`
5. Log into the EC2 cloud using `ssh -i "id_rsa" ubuntu@ec2-54-167-24-114.compute-1.amazonaws.com`
6. Enter the password from your authenticator app