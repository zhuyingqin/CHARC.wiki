创建日期：2020/03/20
修改日期：2020/03/20

## 参数设定
文件名：MicrobialGA.m
### ESN参数设定
``` matlab
config.res_type = 'RoR';                        % 设定储层结构"具体参考：selectReservoirType.m"
config.num_nodes = [200];                       % 储层节点数量
config = selectReservoirType(config);           % collect function pointers for the selected reservoir type
```
### MGA优化算法参数设定
``` matlab
config.num_tests = 1;                           % num of tests/runs[测试次数]
config.pop_size = 50;                           % initail population size. [初始化人口]
config.total_gens = 500;                        % number of generations to evolve[迭代数]
config.mut_rate = 0.02;                         % mutation rate[变异几率]
config.deme_percent = 0.1;                      % speciation percentage; determines interbreeding distance on a ring.
config.deme = round(config.pop_size*config.deme_percent);
config.rec_rate = 0.5;                          % recombination rate[交叉几率]
config.error_to_check = 'train&val&test';       % printed error includes all three errors[打印三者误差之和]
```
### 测试参数
``` matlab
config.dataset = 'narma_10';                    % Task to evolve for[测试数据集]
```

## 构建储层
本案例通过创建单储层结构学习如何构建储层结构
```
文件夹目录：
_Template Reservoir
---- _assess_ReservoirName_.m     [储存状态]
---- _create_ReservoirName_.m     [定义参数]
---- _mutate_ReservoirName_.m     [变异]
---- _recomb_ReservoirName_.m     [交叉]
```
### 定义参数
[CreateROR.m]
```

```
[collectRPRStates.m]
- teacher_forcing: 使用来自先验数据作为神经网络输入
- free-running: t-1的输入作为t的输出

### 测试函数
[testReservooir.m]
``` matlab
train_states = config.assessFcn(individual,config.train_input_sequence,config,config.train_output_sequence);  % 状态矩阵
val_states = config.assessFcn(individual,config.val_input_sequence,config,config.val_output_sequence);        % 状态矩阵

```
