### NodeJS 例子     

#### 1. 安装   
Max 下通过brew安装    
```
brew install node 
```

#### 2. 搭建一个DEMO     

http Server  创建服务      
router   路由url    
读文件   返回浏览器    

server.js     
```

var http=require('http');
var url=require("url");

function start(route){
	http.createServer(function (request, response) {

		var pathname=url.parse(request.url).pathname;
		console.log("Request for "+pathname);
		route(pathname,response);
	}).listen(8888);

	console.log('Server running at http://127.0.0.1:8888/');
}
exports.start=start;
```  

route.js    
```
var fs = require("fs");

function route(pathname,response){
	console.log("route a request for "+pathname);
	//first page
	if(pathname=='/index.htm' || pathname=='/' || pathname=='./index.html'){
		 fs.readFile('./index.html', function (err, data) {
		      if (err) {
		         console.log(err);
		         // HTTP 状态码: 404 : NOT FOUND
		         // Content Type: text/plain
		         response.writeHead(404, {'Content-Type': 'text/html'});
		      }else{	         
		         // HTTP 状态码: 200 : OK
		         // Content Type: text/plain
		         response.writeHead(200, {'Content-Type': 'text/html'});	
		         
		         // 响应文件内容
		         response.write(data.toString());		
		      }
		      //  发送响应数据
		      response.end();
		   });   
	}
	

}

exports.route=route;
```

index.html     
```
<html>
<head>
<title>My First NodeJS Page</title>
</head>
<body>
	Hello World! 
	Boys and Girls    
</body>
</html>
```   

index.js    
```
var server=require("./server");
var router=require("./route");

server.start(router.route);
```   

#### 3. 启动     
```
node index.js   
```   

#### 4 访问    
```
打开浏览器，访问 http://127.0.0.1:8888
```