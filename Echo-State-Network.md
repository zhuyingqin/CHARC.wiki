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