### 储层计算结构定义
```
config.res_type  = "ROR"; 
config.num_nodes =  200 ;
config = selectReservoirType(config);  % 选择储层类型函数
```

collectRoRStates代码解析
```
states  % 输入序列长度*节点数  input_sequence * num_nodes  
```
![1](http://latex.codecogs.com/svg.latex?x(t)=f(Wx(t-1)+w_{in}u(t)))