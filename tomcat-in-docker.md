## 登入 docker<br>
$ docker login<br>
#帳號為docker使用者名稱<br>

***

## 下載tomcat<br>
$ docker pull tomcat<br>


***

## 設定連線http://localhost:8888 <br>
$ docker run -it --rm -p 8888:8080 tomcat:8.0 <br>