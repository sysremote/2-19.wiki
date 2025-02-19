### 项目介绍
主要关于编译相关工作的介绍，包含芯片的介绍，基于该芯片做的编译工作。

### 整体架构的介绍
1. frontend层的工作
2. linalg层的工作
3. backend的工作
4. 量化的实现
5. 运行时的构建

### C++相关
1. CRTP与虚函数对比有什么区别：
2. 判断下面的代码：

```python
#include <iostream>
using namespace std;

void foo(int&& x) {
    cout << "Right value reference: " << x << endl;
}

int main() {
    int a = 10;

    foo(a);
    
    foo(20);
    
    return 0;
}
```

3. auto 和 类型推导

```python
int x = 42;
int y = 42;
auto& xRef = x;
const auto& cxRef = x;
ref = 10;
std::cout << x << std::endl;
auto yRef = y;
yRef = 10;
std::cout << y << std::endl;
```

4. 使用lambda函数实现一个vector的求和

```python
输入：vector<int> vec = {1, 2, 3, 4, 5};
输出：int sum
```

5. 单例模式， 下面代码如何修改可以保证线程安全

```python
#include <iostream>
using namespace std;

class Singleton {
public:
    // 获取单例实例
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

private:
    Singleton() {
        cout << "Singleton created!" << endl;
    }
    
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton* instance;
};

Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* singleton = Singleton::getInstance();    
    return 0；
}
```

### LLVM/MLIR相关
1. 简要描述下 ODS，以及ODS中继承如何实现
2. llvm bytecode 和 llvmir的区别，对llvm jit engine是否了解
3. llvm 指令选择的流程
4. 对于异构的runtime， 如何做到 host和device端分离，如何编译kernel， 如何 launch kernel， 如何做到异步launch，kernel中参数在编译器中采用何种方式摆放
5. mlir 完整ir形式的基本描述是什么样的，语法中op/region/block基本结构的描述， memref / tensor 运行时结构描述
6. pass构建，介绍一个你熟悉的  conversion类的pass，  transform 类的pass， analysis 类的pass 如何构建，在实现过程中有什么区别？
7. 基于linalg方言或backend方言的循环展开和分支合并
8. 流水线并行 的实现

