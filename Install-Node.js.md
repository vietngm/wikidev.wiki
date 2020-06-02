Thường chúng ta sẽ cài NodeJS làm môi trường để chạy chương trình viết bằng Javascript
Trước khi cài đặt NodeJS trên MAC OS chúng ta lên check lại xem máy tính của mình đã cài NodeJS chưa bằng cách chạy lệnh sau trên termial:

```
node -v
npm -v
```

Máy bạn đã cài NodeJS và NPM rồi thì sẽ có kết quả như sau:

```
➜  ~ npm -v
6.14.4
➜  ~ node -v
v14.3.0
```

Nếu bạn chạy lệnh kiểm tre version của nodejs mà không thấy hiện gì lên, thì chúng ta cùng bắt tay vào cài nodejs cho MAC OS:

Các bạn cài nodejs qua homebrew

Các bạn mở terminal và thực hiện các lệnh sau để cài homebrew:

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Cài NodeJS

```
~ brew install node
```

Kiểm tra phiên bản nodeJS

```
brew -v
```
