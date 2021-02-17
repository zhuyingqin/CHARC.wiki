### 储层计算结构定义
```
config.res_type  = "ROR"; 
config.num_nodes =  200 ;
config = selectReservoirType(config);  % 选择储层类型函数
```

collectRoRStates代码解析
```
states               % 输入序列长度*节点数  input_sequence * num_nodes   
states{k}(n-1,:)'    % 节点数*输入序列长度  num_nodes * input_sequence
individual.W{i,k}    % 节点数*节点数  num_nodes *  num_nodes

% n 为输入序列索引    i、k为储层索引

x{i}(n,:) = x{i}(n,:) + (W{i,k} * W_scaling(i,k) * states{k}(n-1,:)')'  % 此部分为简化版本 
states{i}(n,:) = active_Fcn{i}(input_weights{i} * input_scaling(i) * [bias_node input_sequence(n,:)]) + x{i}(n,:)
```
![1](http://latex.codecogs.com/svg.latex?x(t)=f(Wx(t-1)+w_{in}u(t)))