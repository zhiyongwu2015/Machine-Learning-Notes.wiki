# Decision
## The define of Decision Tree
&emsp;&emsp;决策树是一种描述对实例进行分类的树形结构。决策树由node和directed edge组成，节点的种类有internal node 和 leaf node.内部节点表示一个特征或者属性，leaf node表示一个类。 决策树学习算法包含特征学习、决策树的生成、决策树的剪枝。常用的方法有ID3、C4.5、CART.   
### 特征选择问题
&emsp;&emsp;选择出对数据具有分类能力的特征，进而提高决策树学习的效率。特征选择的准则是信息增益或信息增益比。
#### 信息增益
&emsp;&emsp;为了较好的介绍信息增益和信息增益比，先给出商和条件商的定义。entropy是表示随机变量不确定性的度量。其概率分布为：   
<center>P(X=x_i)=p_i<\center>    
随机变量X的熵的定义：   
                 H(x)=-sum(i=1,n)p_i*log(p_i)   
&emsp;&emsp;特征A对训练数据集D的信息增益g(D,A),定义为集合D的经验熵H(D)与特征A给定条件下D的经验条件熵H(D|A)之差：   
                               g(D,A)=H(D)-H(D|A)   

