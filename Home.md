# C++基础知识
## 01 C++概述
一. C++ 程序设计
 1. C++(cplusplus)概述
    1.1  C++语言简史
         1) 1980年 bell 实验室对c语言进行改进与扩充,称为"带类的C"
	 2) 1983年 正式命名为 "C++"
         3) 1998年 ISO 正式发布C++标准并投入使用，C++98 也被称为 "标准C++"
    1.2  C 与 C++ 渊源
         C++ 是 C 扩充，C++包含了整个C:
	 区别：
	 C语言优点： 1.语法灵活
	             2.运行效率高
		     3.可移植性好·
		     ...
	 C语言缺点：1.类型检查机制比较弱
	            2.C语言缺少代码重用的机制
		    3.....
	 C++:
	         1.类型检查机制比较强
		 2.提供函数及运算符重载
		 3.提供模板机制，形成泛型编程
		 4. 提供异常处理机制，提高代码健壮性。
		 .....

         最大的区别：  C++引入了面向对象的编程思想。

  2. 面向对象的编程思想
       编程思想：就是借助计算机程序对现实中的问题提供的解决方法和思路；
       面向对象：在问题的解决过程中，将问题的核心抽象成一个对象，以后所有的操作都是
                 围绕对象进行，换句话说，以这个对象为核心，提供问题的解决方案。

  3. 面向对象编程思想的三大特征
  
      3.1   封装性
              作用：  数据保护
      3.2   继承性
              作用:   代码复用
      3.3   多态性
              作用:   代码扩展
## 02 面向对象
一.面向对象
 1. 相关概念：
    1. 对象(object)
        现实生活角度：  现实中存在的实物。
	编程角度：      变量

    2. 类(class)
        现实生活角度：  类是对现实中存在的实物的抽象描述。 
	编程角度：      类型 
 
    3. 类与对象关系：
         现实生活角度：  类是对象的描述。对象是类的事例；
	 编程角度:       类是对象的类型，对象是类的变量

 2. 类的定义
      类的组成：  数据成员
                  成员函数
		  成员的访问属性

      定义格式：
                  class  类名
		  {
		      数据成员; 
		      成员的访问属性:
		      成员函数 ;
		  };
     成员的访问属性:  public    (公有)
                      protected (保护)
                      private   (私有)   缺省

     类的设计注意事项：
     1.  类设计核心是数据成员，因为功能函数主要是提供来操作数据的；
     2.  类在设计过程中，数据尽量私有，函数尽量公开，对于私有数据，提供公有方法间接访问；
     3.  类中数据成员在类定义时尽量不要赋初值；
     4.  不能使用 auto  register extern 存储类型修饰成员变量；

  3. C++的标准输入输出  
      
        头文件： #include <iostream>
	         using namespace std;

	运算符:   <<     >>
        <<: 输出运算符使用：  cout << 输出数据 << ....
	>>: 输入运算符使用：  cin >> 变量1 >> ....

        ostream   cout;
	istream   cin;

  4. 对象的实例化：

        1.  利用类名 实例化对象：
	     class  A
	     {
	        ...
	     };

	     A  a,b,c;
	 2.  定义类的同时 实例化对象：
	     class  A
	     {
	        ...
	     }a,b...c;
	 3.  动态实例化对象：
	     class  A
	     {
	        ...
	     };

	     new 运算符：(new exprssion) 
	           类型* p  =   new 类型 ;          (单个对象)
		   类型* p  =   new 类型[数量] ;    (多个对象)
	      
	     A* p  = new A;
	     int *q = new int;
	     int *k = new int[10];

	     delete 运算符：  delete p;
	                      delete []k;

	 注意： 实例化对象的过程，其实是给对象分配内存的过程，分配内存的大小，取决于类中的数据成员。

  5. 类成员的访问：

         1.  对象：  对象.成员;
	 2.  对象指针：  对象指针->成员

	 对成员的访问，要注意成员的访问属性，对公有成员的访问，可借助于对象/对象指针 直接访问，
	 但如果 对私有或者保护成员的访问，一般都是要借助于公有函数间接访问。

  6. 类的嵌套

       在一个类的定义过程中，类体内又存在一个完整的类定义。
       class  A
       {
          ...
	  class B
	  {
	     ...
	  };
       };

       注意： 如果类B访问属性是公有的，则在A类外，可以通过 A::B 来访问嵌套类B; 
              否则，则在A类外，无法访问嵌套类B; B类的作用域仅限于A类中，那么如果
	      需要在A类外访问B类中的成员，则需要在A类中提供B类的数据成员，

	衍生的知识点：  命名空间(namespace)

	作用： 防止同一作用域中类的命名冲突；
	命名空间的本质:  类的嵌套

       namespace yu            namespace  wang
       {                        {
	 class  A                 class A
         {                        {
	    ...                      ...
	 };                       };
      };                        };


     wang::A    a;
     
      using namespace wang;
      A  a;

  7.成员函数的重载(overload)

    重载： 同一作用域下,实现不同功能的函数具有同一个函数名的现象；
    重载的条件：
      1.  函数的参数类型不同：
      2.  函数的参数个数不同;
      3.  特殊情况....(???)

     注意: 仅返回值类型不同是不能作为重载条件；

     内部原理： 名字粉碎

     注意事项： 具有缺省参数的函数的重载、如果函数调用时，只需要传递相同数量的
                参数的话，此时要避免重载。


    
## 03 构造和析构
一. 类的构造与析构
1. 构造函数：
    主要作用： 类对象实例化时候，用指定的数据初始化对象的数据成员；
    最大作用： 实例化对象：
               如果没有构造函数，就实例化不了对象、

    特点：
     1.   构造函数是类的成员函数;
     2.   构造函数必须和类名相同;
     3.   构造函数不允许有返回类型，
     4.   构造函数允许存在多个，只要能形成重载；
     5.   构造函数是被回调的。是在对象实例化的同时被系统回调的；
     6.   如果在类设计时，没有显式提供构造函数，则编译系统会提供一个缺省的构造函数；
          缺省的构造函数具有如下格式：
	     classname::classname(void)
	     {
	     }
     7.   如果在类设计时，一旦显式提供构造函数，则编译系统不会再次提供一个缺省的构造函数；

     必须提供构造函数的时机？
      1)  对象实例化同时需要利用指定数据初始化对象数据成员；
  
 2. 析构函数：
     析构函数的作用和构造函数的作用恰恰相反，对象销毁的时候用来回收系统为对象分配的资源；

     特点：
     1.   析构函数是类的成员函数;
     2.   析构函数名称是类名前加上~符号;
     3.   析构函数不允许有返回类型，
     4.   析构函数是无参函数；
     5.   析构函数是被回调的。是在对象消亡的同时被系统回调的；
     6.   如果在类设计时，没有显式提供析构函数，则编译系统会提供一个缺省的析构函数；
          缺省的析构函数具有如下格式：
	     classname::~classname(void)
	     {
	     }
     7.   如果在类设计时，一旦显式提供析构函数，则编译系统不会再次提供一个缺省的析构函数；


     必须提供析构函数的时机？
     类中有指针类型的成员，且利用该成员动态申请了空间，则必须要显式提供析构函数，以便在析构函数内部
     手动回收堆内存。

  3. new  运算符:
      new 运算符使用方式：
          
	类型  *p  = new  类型(初始化数据);  
	类型  *p  = new  类型[数量]; 

	面试题： 1.  new 与malloc 的区别？
			 1.  new 是运算符,malloc 是一个函数
			 2.  new 动态实例化对象时，会引起构造函数调用，malloc 不会；
			 3.  new 动态实例化对象时，需要用delete运算符来回收；malloc 需要free来回收；

			 int  *p = new int;     <=>   int  *p = (int*)malloc(sizeof( int));
			 int  *p = new int(7);  <=>   int  *p = (int*)malloc(sizeof( int));  *p = 7;

		 2.  int  *p = new int(7) 与 int  *p = new int[7] 的区别;
		     () :  代表仅实例化一个对象，并且用()中的数据为对象初始化
		     [] :  代表仅实例化一个对象数组的；

   4. 隐式构造:

      作用：  将数据转换为一个类对象。转换时要借助构造函数，转换的过程叫做隐式构造；

              转换格式       类名(参数列表);

      注意： 1.隐式构造出的对象是一个临时对象，构造语句结束后将立即析构。
             2.为了避免对象实例化的同时隐式构造，则可以使用 explicit 关键字修饰构造函数。
      
   5. 拷贝构造
        作用：  实例化对象同时借助于已有对象的数据来初始化新对象数据成员。

	格式:   类名::类名(const 类名 &对象名)
	        {
		    ...;
		}

	 
	衍生的知识内容： 引用 (reference)
	
        1. 表面理解：  引用是变量/对象的别名。
	2. 本质理解：  引用是变量或者对象内存地址的别名。对引用的操作相当于对该内存地址解引用。

	3. 引用的定义和使用：
	    
	     类型&  引用名 = 同类型变量/对象;
	     例子：  int  a;
	             int& ref_a  = a;   OK

                     int& ref_a;        error    //引用必须初始化
		     ref_a = a;

	   注意:  1. 一旦定义了一个变量/对象的引用，则该引用不能在引用其他变量/对象；
	          2. 定义引用系统不会为引用分配内存
		  3. 不能定义数组的引用。
		  4. 如果形参需要引用类型，则实参传递同类型对象/变量；

	   面试题： 引用与指针的区别? 那个更安全？

	     
	            共同点： 内部使用的都是 对象(变量) 的地址；
		    不同点： 指针变量需要内存空间的开辟，用于存放 对象(变量) 的地址；
		             引用则直接利用地址操作对象(变量)，不占有内存；
		    安全性： 使用引用要远远安全于指针变量：原因如下：
		             引用定义时必须要指定是哪个对象(变量)，要求对象(变量)已经存在；
			     而指针变量的定义没有严格要求在定义时有明确指向，所以会导致产生
			     空指针或者野指针；我们知道对空指针和野指针的操作是十分危险的；

       
       必须显式提供拷贝构造函数的场景？
	  如果类中存在指针类型的数据成员，并利用该成员动态申请了内存，则需要提供拷贝构造函数，
	  以免利用缺省的拷贝构造函数引起浅拷贝，从而导致double free 问题的产生。
	               
	      
        



## 04 封装性
一.类的成员
  1. 内联函数：
     作用： 解决一些小型函数被频繁调用造成的栈空间消耗的问题；
     原理:  内联函数被调用时，并不入栈，而是将函数体代码拷贝到函数调用处。
     定义/声明内联函数的形式：
       1. 显式声明
            在类外用inline关键字修饰成员函数；
             inline 返回类型 类名::函数名(形参列表)
	     {
	        ....
	     }
       2. 隐式声明
            将成员函数的实现放置在类内，

      成为内联函数的条件：
      1.  函数体内不能有结构控制语句;
      2.  函数体内不能有循环语句;
      3.  函数体内不能有分支语句;
      3.  函数体内不能有递归调用;

      简单来说： 内联函数体内只具有表达式语句；

  2.  this 指针
      
       当成员函数被调用时,编译系统会先将调用对象的地址赋值给this指针，然后调用
       成员函数，并将this指针隐含传入被调用的成员函数，在被调的成员函数中对其他成员
       访问隐含都是通过this指针访问的。

         简单来说，this 指针是用于成员函数内部区分调用对象的；

   3. 静态成员
       3.1  静态的数据成员
            作用： 实现在不同的类对象间数据共享；

	    静态成员的理解：
	    1. 静态成员是具有全局性质的，相当于将全局的变量/函数 放置到了类内，并受
	       类的访问属性约束；
	    2. 静态成员属于某个类，但不属于任何该类的对象；
	    3. 静态数据成员在类外必须做一次且只能是一次定义性说明;
	    4. 静态成员不必非要用类对象来访问，可通过  类名::静态成员 直接访问
	       前提是访问属性允许；

      3.1  静态的成员函数
            1、 静态的成员函数内部只能直接访问类的静态成员(数据成员/成员函数)，
	        不能直接访问非静态成员的。没有this指针
	    2.  类设计过程中，如果在类内提供了一个静态成员函数，则一般都要提供一个当前类对象/对象引用/
	        对象指针做函数参数，以便通过参数来访问非静态成员。
            3.  静态成员函数在类内声明时加static修饰,但在类外定义时，不能加static 修饰
  
   4. 友元机制
      作用： 用于突破类的访问属性限制，从而直接访问类中所有成员的方式；
      C++友元机制有两大分类：
       1. 友元函数
            1) 友元函数必须要到类中去声明；
	    2) 友元函数不是类的成员函数；
	    3) 友元一般都要提供一个当前类对象/对象引用/对象指针做函数参数，以便通过参数来访问类成员。
	    4) 友元函数在类外实现不要加friend关键字。

	    友元函数的声明格式：
	         friend 类型 函数名(形参列表);
       2. 友元类
            友元类其实是友元函数的扩展，相对于友元函数来说，友元类相当于某个类将访问属性对
	    友元类中的所有成员函数公开。

            成员函数做友元函数：
            设计步骤：
	    1. 先声明 声明友元函数的类；
	    2. 定义友元函数所在的类;
	    3. 再定义声明友元函数的类；
	    4. 实现友元函数
   5. 类的常量成员
        5.1  常量数据成员：
	       用 const 关键字修饰的数据成员，
	       常量数据成员的初始化方法：
	       初始化列表：
	           位于构造函数之后，用  ：分隔，利用初始化列表可以给常量成员初始化，

		注意: 虽然初始化列表此时是给常量成员初始化，但注意初始化列表可以给所有成员初始化。
		      如果借助初始化列表给多个数据成员初始化。 用 ，隔开

	5.3  常量成员函数：
               用 const 关键字修饰的成员函数，请注意 const 放置在函数后面；
	       
	       常成员函数的特点：

	       1. 常成员函数内部是无法修改数据成员的
	       2. 常成员函数往往是提供给 只读对象 调用的；
	       3. 常成员函数相当于在类内对数据成员设置一层访问属性；
	       4，常成员函数内部是无法调用非常成员函数，这样就保证了数据在常成员函数内部是无法得到修改的；
	       5，常成员函数内部只能调用常成员函数，
	       6. const 关键字可用于函数重载的区分。

	       7. 用const 修饰成员函数,本质上是修饰了传递给成员函数的 this 指针。
## 05 继承性
一.继承性
1.  继承性的作用：
     代码复用
     简单理解： 在已有类的基础上生产新的类,使得新的类具有已有类的成员；
2.  相关术语：
     父类(基类)：    继承性在已有类的基础上生产新的类，已有的类称为   父类/基类
     子类(派生类)：  继承性在已有类的基础上生产新的类，新生成的类称为 子类/派生类
     继承:           将已有类的成员变成新生成类的成员
     派生：          在继承的基础上增加新成员。
 3.  派生类的定义
       定义格式：  

          class  派生类名 :  [继承方式] 基类
	  {
	       新增成员;
	  };

       继承方式:  public,private,protected;
                  缺省为 private；

       继承方式对继承下来的成员访问属性的改造：
       1.  public：  继承下来的成员保持在基类的访问属性不变;
       2.  private： 继承下来的成员在派生类中的访问属性全部改造为私有;
       3.  protected： 继承下来的成员在派生类中的访问属性除私有属性不变，其余全部改造为保护;

       但请注意：从基类继承的私有成员，则派生类中是不可直接访问的；只能通过基类为该成员提供的公有
                 方法间接访问。

      实际运用中，除非特殊要求，则派生类强烈建议对基类进行公有继承。	

  4. 派生类的构造和析构顺序
   
      1. 基类先构造
      2. 派生类构造

      3. 派生类先析构
      4. 基类后构造
      
        在C++中派生类构造函数的一般形式为:
	派生类名::派生类名(参数总表):基类名(参数表)
	{
	     //派生类新增数据成员的初始化语句
	}
    
      具有对象成员的派生类构造和析构顺序：

      1. 基类先构造
      2. 对象成员构造 (如果对象成员有多个，按照类中声明的顺序依次构造) 
      3. 派生类构造

      4. 派生类先析构
      5. 对象成员析造
      6. 基类后构造

        具有对象成员派生类构造函数的一般形式为:
	派生类名::派生类名(参数总表):基类名(参数表),对象成员名(参数表)
	{
	     //派生类新增数据成员的初始化语句
	}

	具有多个基类的派生类构造和析构顺序：
	      1. 基类先构造   (如果基类有多个，按照继承顺序依次构造) 
	      2. 对象成员构造 (如果对象成员有多个，按照类中声明的顺序依次构造) 
	      3. 派生类构造

	      4. 派生类先析构
	      5. 对象成员析造
	      6. 基类后析构

  5.多继承：
     利用多个基类生成派生类的方式，叫多继承
	
      派生类定义格式：  

          class  派生类名 :  [继承方式] 基类1,[继承方式] 基类2,....
	  {
	       新增成员;
	  };

     注意： 1. C++虽然支持多继承，但同一个基类不能被继承多次。
            2. 如果想在派生类中具有多个基类的成员，我们可以通过提供多个基类的对象做派生类
	       成员来实现

      5.1  多继承带来的二义性问题及解决方案

	      二义性问题： 在多继承方式中如果不同的基类具有相同的成员，经过继承后，在派生类中访问如果未加
	                   修饰，那么会造成同名成员访问冲突的问题，

	      解决方案：  在同名成员访问前用基类名和:: 修饰成员，表名成员的来源；

  6. 继承性涉及的规则：
       6.1   支配规则
              在派生类中如果新增了和基类继承下来的成员完全相同的成员，那么对该成员的访问未加修饰，
	      优先使用新增成员。

              问题： 如何判断二义性问题的存在和是否使用支配规则？
                     判断同名成员是否有一个是新增，如果是新增，则使用支配规则，否则请注意避免二义性问题。

       6.2   赋值兼容规则
              赋值兼容规则探讨具有亲缘的类对象之间是否可以相互赋值。

	      1. 派生类对象可以直接赋值给基类对象，相当于对应成员的赋值，但是反之不可以。
	      2. 派生类对象地址可以赋值给基类指针，但基类指针变量只能访问派生类中从基类继承的成员，反之不可以
	      3. 派生类对象可以赋值给基类引用，但基类引用只能访问派生类中从基类继承的成员，反之不可以
	 
  5.多重继承：     
  
     一个派生类再作为基类派生其他类的继承方式；

     注意：派生类只需要向直接基类参数传递,不能绕过直接基类向间接基类参数传递，
           只能一层一层向上传递。

  6. 虚继承

       解决问题：因公共基类多重继承后，派生类存在多个公共基类的拷贝(成员)，
                 引起二义性问题的存在。

       虚继承格式：
                   class B ：public  virtual  A
		   {
		       ...;
		   };

      注意：1. 虚基类的所有派生类(直接/间接) 都需要对虚基类进行参数传递(前提是虚基类的构造函数需要参数)；
            2. 最终派生类对象实例化时，虚基类构造函数只能由最终派生类引起调用；

    
	      

        




     

## 06 多态性
一. 多态性
    作用： 代码扩展
    1. 什么是多态性？
       一般理解： 不同对象对同一函数的调用产生不同结果的现象。
    2. 多态性的分类：
        2.1  编译时多态性(静态多态性/静态联编/早绑定)
	      实现：  重载
	              1) 函数重载 (同一作用域实现不同功能的函数使用了同一个函数名)
		           重载条件：  1. 形参类型不同
			               2. 形参个数不同
				       3. const 关键字可用于重载区分
		      2) 运算符重载 (***)
		          实现:  1. 成员函数实现运算符重载
			         2. 友元函数实现运算符重载

	 2.2  运行时多态性(动态多态性/动态联编/晚绑定)
	        实现：  虚函数  (***)
    3.运算符重载
        含义:  对已有的运算赋予新的运算规则，使得新规则和系统已有规则同时存在。
	实现： 1. 定义一个函数，在函数体内实现运算符的运算规则；
	       2. 告诉编译器该函数是针对某运算符的重载函数；
	           借助 operator 关键字

	不能重载的运算符：  .     .*     ::    ?:   sizeof

         3.1. 成员函数做运算符重载函数的定义格式：

	               返回类型 类名::operator运算符(操作数)
	                {
			      //运算规则
			}

			A  A::operator+(A&...)
			{
			}

	   成员函数做运算符重载函数：等价于用左操作数做调用对象，调用了运算符重载函数，并将
	                              右操作数做参数传入运算符重载函数；
	    
	   成员函数做运算符重载函数时，函数参数往往要比操作数少一个,因为this指针可隐含传入左操作数。

	   成员函数做运算符重载函数时,不能定义为静态的成员函数，因为静态成员函数没有this指针；

	   c  =   a + b   <==> a.operator+(b);

	    单目运算符(++ / --)的重载
            
	    前置：
            返回类型 类型::operator++()  / 返回类型 类型::operator--()

	    后置：
            返回类型 类型::operator++(int)  / 返回类型 类型::operator--(int)

         3.2. 友元函数做运算符重载函数
	      场景： 当某运算符的左操作数不再是当前类的对象时，此次运算符的重载将需要利用友元函数来
	             实现；
	      不能用友元函数重载的运算符：  =    ()    []    ->

	       返回类型 operator运算符(操作数)
	       {
			      //运算规则
	       } 

	  3.3. 实现将类对象转换成某种数据类型的方法

	      C++ 提供了 转换函数 可以实现将类对象转换成某种数据类型

	      转换函数的特点：
	      1. 转换函数是类的成员函数;
	      2. 转换函数无返回类型;
	      3. 转换函数是无参函数;
	      4. 转换函数往往只能转换一个数据
	      5. 转换函数是一个回调函数
	      6. 转换函数必须是一个非静态的成员函数

	  3.4. << 和 >> 运算符的重载：
	       
	        friend  ostream& operator<<(ostream&,A&);
		friend  istream& operator>>(istream&,A&);

	  3.5  " = " 赋值运算符及重载

	       1. 如果在类定义时,没有显式提供赋值运算符重载函数，编译系统会缺省提供; 
                  完成同类对象对应成员的赋值;
	       2. 当类中有指针成员,并利用该成员申请了堆内存,则强烈建议自己提供赋值运算符重载函数,
	          避免编译系统缺省提供的赋值运算符重载函数引起 "浅拷贝"，造成"double free"
	       3. 赋值运算符重载函数只能用成员函数来实现;

    4.运行时多态性
       实现:  虚函数:

       面试题: 如何区分 重载(overload)，隐藏(hide)与 覆盖(覆写 override)？

                class  A
		{
		   ...
		 public:
		     void Print(void);
		     void Print(int);
		     void show(void);

		     virtual void  Display(void);
                     ...
		};
		class  B :  public A
		{
		   ...
		 public:
		     void show(void);
                     ...
		};
		class  C :  public A
		{
		   ...
		 public:
		     void Display(void);
                     ...
		};


               重载: 同一作用域   void Print(void)  和  void Print(int) 
               隐藏: 派生类中提供和基类继承下来的成员(非虚函数)完全相同的成员
	             A::show   和  B::show
	       覆盖: 派生类中提供和基类继承下来的成员(虚函数)完全相同的成员
	             A::Display   和  C::Display

	5.运行时多态性的实现条件
	   1.  基类必须具有虚函数的；
	   2.  派生类覆写虚函数的；
	   3.  用基类的指针/引用接收 同类族的对象/对象地址
	   4.  用基类的指针/引用类调用虚函数；
	   5.  派生类必须公有继承基类

	6. 运行时多态性的实现原理
	   
	    运行时多态性的实现不使用赋值兼容原则，内部使用虚函数表

	    1. 编译系统会为每一个具有虚函数的类提供一个虚函数表，并为每一个类对象
	       提供虚表指针来访问该虚表；
	    2. 虚函数表中记录该类虚函数的地址，
	    3. 当基类的指针或者引用接收同类族对象时，系统会更新虚函数表，如果同类族对象对应的
	       类中覆写了虚函数表中函数，则用同类族对象对应的类中的虚函数地址更新原有表中同名的
	       虚函数地址；
	    4. 当基类的指针或者引用调用虚函数时，系统会根据虚表指针访问虚表找出虚函数实际的地址
	       进行函数调用、


	 面试题: 构造函数能不能设为虚函数，析构函数能不能设为虚函数，是否需要请举例说明？

                 1.构造函数不能设为虚函数
		 2.析构函数需要设为虚函数,为了防止基类指针接收了派生类的地址，然后对基类指针
		   进行 delete 操作，导致派生类析构函数无法调用，可能会造成内存泄露的风险；

	 
          7. 单例模式的设计实现：

	      单例模式：设计一个类，但该类只能实例化一个对象；
              单例模式设计要点

		      1.构造函数私有化；
		      2.在类内提供一个静态方法，用于对象实例化
		      3.提供一个静态的对象指针做成员；
		       

	      分析: 需求涉及对象实例化，优先考虑构造函数的设计：

	            一般情况： 构造函数公有化; 但是构造函数一旦公有，那么是可以实例化多个对象；
		    考虑 构造函数设为保护类型，那么我们直到此时的类将成为抽象类，将无法实例化对象
		    唯一方法：将构造函数私有化
	  
       



	           

## 07 C++泛型编程
一. C++泛型编程
1.  C++泛型编程是什么思想？
    C++泛型编程追求逻辑相同，类型不同的数据的通用行为。

2.  C++泛型编程的实现方式？
    C++ 模板机制
    模板机制: 借助类型参数(类型变量)来产生一系列函数或者类的方法；

	   int    max ( int a , int b )         { return ( a > b ) ? a , b ; }
	   long   max ( long a , long b )       { return ( a > b ) ? a , b ;}
	   double max (double a, double  b )    { return ( a >b)? a , b ; }
	   char   max ( char a , char b )       { return ( a > b ) ? a , b ;}

           TYPE  (int long double char...)
	  
	   template <class TYPE，class T>
           TYPE  max ( TYPE a , TYPE b )      { return ( a > b ) ? a , b ; }

3. 模板的分类
    3.1   函数模板
    3.2   类模板

4. 函数模板
     4.1  模板声明  (声明类型参数)
           template <class TYPE>  /  template <typename TYPE>
     4.2  函数定义   (将类型参数用于函数定义)
           TYPE fun(TYPE a,int n)
	   {
	       // 函数体
	   }

    函数模板的使用：
     1.  实例化模板(具体化)  将函数模板具体化为模板函数；
            1)隐式实例化:  让系统根据实参类型来具体化模板
	                   fun(实参);   fun(2.4,5.0);--->double
	    2)显式实例化:  让用户指定实际类型参数 
	                   fun<实际类型>(实参);
     2.  对具体化后的模板函数进行调用；

5. 类模板
     典型应用：  数据存储与管理   (容器)
     5.1  模板声明  (声明类型参数)
           template <class TYPE>  /  template <typename TYPE>
     5.2  类定义   (将类型参数用于类体内)
           class  类名
	   {
	       // 类体内
	   }; 
	   要求:类型参数在类体内至少使用一次
     类模板的使用 
        1.  实例化模板(具体化)  将类模板具体化为模板类；
	     模板名<实参类型>
	2.  对具体化后的模板类进行对象实例化；
	     模板名<实参类型>    对象;
	3.  借助对象访问类成员；

	类模板定义注意事项：
	1.  如果类模板中成员函数在类外实现时,每一个成员函数实现前必须要重新声明类型参数；
	2.  用 类名<类型参数>::  修饰类成员；
	3.  模板定义必须和模板内成员(成员函数)实现放置在同一个文件里



## 08 STL
一. STL编程
1. STL(Standard Template Library) 标准模板库
   是C++标准库中的一部分，标准模板库内部采用模板机制，实现了一系列
   在计算机领域常用的数据结构和通用算法，

   学习参考网站:  www.cplusplus.com 
                  www.cppreference.com
2. STL编程
    利用STL 中的数据结构和通用算法来开发满足实际需求的任务。
3. STL 的六大组件
    1. 容器     (container)    ***
    2. 迭代器   (iterator)     ***
    3. 算法     (algorithm)    ***
    4. 仿函数   (functor)      **
    5. 适配器   (adaptor)
    6. 分配器   (alloctor)
4. 容器     (container)
   4.1  顺序容器
        vector         ***
	list           ***
	dequeue 
   4.2  关联容器
        set
	multiset
	map            ***
	multimap
   4.3  容器适配器
        stack           **
	queue
	prority_queue

5.  vector (矢量/向量)
    vector： 内部实现： 动态数组

    必须掌握的方法：
     1.  容器判空                    bool empty() const;
     2.  获取容器元素个数            size_type size() const;
     3.  增加元素                    void push_back (const value_type& val);	
				     iterator insert (iterator position, const value_type& val);
				     void insert (iterator position, size_type n, const value_type& val);
				     template <class InputIterator>
				     void insert (iterator position, InputIterator first, InputIterator last);
     4.  删除元素                    void pop_back();
                                     iterator erase (iterator position);
                                     iterator erase (iterator first, iterator last);
     5.  查找元素                    reference at (size_type n);
                                     reference operator[] (size_type n);
     6.  更新元素                    reference at (size_type n);
                                     reference operator[] (size_type n);
     7.  清空容器                    void clear();
     8.  元素遍历      
                8.1   循环遍历
		      for(int i = 0; i < vect.size();i++)
		           vect[i] / vect.at(i)
		8.2   迭代器
                        vector<int>::iterator  iter;
                        for(iter = vect.begin(); iter != vect.end(); iter++)
			{
                             *iter
			}

6.  迭代器 (iterator)
     作用： 是用来访问容器中的元素，

     迭代器类似于一个指针，通常将迭代器叫 "泛型指针"，迭代器本质上是一个类模板，
     内部封装了一个指针变量做成员，重载了指针操作相关的运算符，使得对象可以像指针
     一样使用。
     
     例子：
     template <class T>
     class Ptr
     {
     public:
         ptr(T *q)  {p  = q;}
         T* operator->()  {return p};
         T& operator*()  {return *p;};
	 operator bool()  {return p != NULL};
     private: 
        T   *p;
     };
    
     迭代器的使用： 

     1. 实例化迭代器对象： 
         格式:   容器名<元素类型>::iterator    iter;

     2. 对迭代器进行赋值：         
           iter = xxxx.begin();   // xxxx 代表某个容器对应的类对象；

     3. 利用迭代器访问元素：
           *iter


  7. 衍生的知识：
      
      谓词(Predicate):  返回类型为bool的普通函数或类成员函数；

      一元谓词(UnaryPredicate):   参数只有一个的谓词
      二元谓词(BinaryPredicate):  参数只有两个的谓词


     仿函数(functor):  又称函数对象，
     实现了函数调用运算符()的类的对象，该对象可以表现出函数的行为或特征；

     例子:  class functor
            {
              public:
                 int operator()(int a,int b)
		 {
		     return a + b;
		 }
	    };

	    functor  ft;

	    int res = ft(6,9);  //对象可以像函数一样使用


	 C++内置的函数对象(仿函数)

	   #include <functional>

6.  list 
     list 内部实现： 双向链表

     必须掌握的方法：
     1.  容器判空                    bool empty() const;
     2.  获取容器元素个数            size_type size() const;
     3.  增加元素                    void push_back (const value_type& val);
                                     void push_front (const value_type& val);

				     iterator insert (iterator position, const value_type& val);
				     void insert (iterator position, size_type n, const value_type& val);
				     template <class InputIterator>
				     void insert (iterator position, InputIterator first, InputIterator last);

     4.  删除元素                    void pop_back();
                                     void pop_front();
                                     iterator erase (iterator position);
                                     iterator erase (iterator first, iterator last);
				     void remove (const value_type& val);
				     template <class Predicate>
				     void remove_if (Predicate pred);

     5.  查找元素                 std::find(l.begin(),l.end(),val);
                                  template <class InputIterator, class UnaryPredicate>
                                  InputIterator find_if (InputIterator first, InputIterator last,
				                         UnaryPredicate pred);
     6.  更新元素                     

     7.  清空容器                    void clear();
     8.  元素遍历      
                        list<int>::iterator  iter;
                        for(iter = l.begin(); iter != l.end(); iter++)
			{
                             *iter
			}
7. map(映射)
    map 内部实现： 红黑树
   
     typedef pair<const Key, T> value_type;

    必须掌握的方法：
     1.  容器判空                    bool empty() const;
     2.  获取容器元素个数            size_type size() const;
     3.  增加元素                    
                                     pair<iterator,bool> insert (const value_type& val);
				     iterator insert (iterator position, const value_type& val);
				     template <class InputIterator>
				     void insert (InputIterator first, InputIterator last);
				     mapped_type& operator[] (const key_type& k);

     4.  删除元素                    void erase (iterator position);
				     void erase (iterator first, iterator last);
				     size_type erase (const key_type& k);

     5.  查找元素                    iterator find (const key_type& k);
                                     mapped_type& operator[] (const key_type& k);
     6.  更新元素                    mapped_type& operator[] (const key_type& k);    

     7.  清空容器                    void clear();
     8.  元素遍历      
                        map<int,string>::iterator  iter;
                        for(iter = l.begin(); iter != l.end(); iter++)
			{
                              cout << *iter.first<<':'<<iter -> second
			}

		    mp;

		    pair<int,string>  pr1(1,"noew");
		    mp.insert(pr1);

		    mp.insert(pair<int,string>(1,"noew"));
		    mp.insert(make_pair(1,"noew"));

		    mp[1] = "noew";
8. 适配器

    容器适配器： 将一个顺序容器转换为 stack,queue,prority_queue 容器

                 例子：   vector<int>   v;
		          stack<int,vector<int>>  s(v);

    函数适配器：将二元函数转换为一元函数
                bind1st
		bind2st

		bind2nd(less<int>(),0)

		
                          

			
## 09 输入输出流
一. C++ IO流
 1.标准IO流
    istream  输入流     cin
    ostream  输出流     cout

    掌握内容：

     friend istream& operator>>(istream&,const classname&);
     friend ostream& operator<<(ostream&,const classname&);

 2.文件流    
    
    ifstream  文件输入流     文件读取
    ofstream  文件输出流     文件写入

    fstream   

  3. 文件操作的流程
      1. 实例化 ifstream / ofstream / fstream 对象;

         ifstream   ifile;
      2. 打开文件，使得对象与某文件相关联；
         ifile.open(file);	
	 !ifile  
      3. 借助对象及相关类方法，访问文件
          读取文件：
	    格式化读取:  istream::operator>>
	    单字符读取   int get();
	    行读取：     istream& getline (char* s, streamsize n );
            块数据读取   stream& read (char* s, streamsize n);
           辅助读取函数： bool ifstream::eof();

         写入文件：
	     格式化写入:  ostream::operator<<
	     单字符写入： ostream& put (char c);
             块数据写入:  ostream& write (const char* s, streamsize n);
      4. 利用close方法关闭文件。


      随机读取
         istream& seekg (streampos pos);	
         istream& seekg (streamoff off, ios_base::seekdir way);
      
         way： ios::beg
	       ios::cur
	       ios::end

      随机写入
         istream& seekp (streampos pos);	
         istream& seekp (streamoff off, ios_base::seekdir way);
      
         way： ios::beg
	       ios::cur
	       ios::end

## 10 异常处理
一. C++ 异常处理机制
1. 什么是异常?
   程序运行过程中，因各种因素造成的运行不正常的现象。
2. 异常处理的相关术语
    异常抛出:  简单理解就是 汇报异常;
    异常捕捉:  获取抛出异常的过程;
    异常处理： 对捕捉到的异常进行响应;
3. C++ 异常处理机制
    C++异常处理机制是要求，异常抛出，异常捕捉，异常处理分别交由不同的
    模块处理，异常抛出的模块至负责异常汇报，汇报时需向异常捕捉模块传递
    异常的信息，方便异常处理。
4. C++ 异常处理的实现

   C++异常处理分为3个部分：

   4.1 异常抛出 (throw 语句):    
     语法格式：  throw  表达式;
          表达式：可以是一个常量，变量，对象；
	          代表的含义有两层：一层是异常的信息数据;
		                    数据类型也作为异常类型；

   4.2 异常检查 (try 语句(块)):  
      语法格式： try
                 {                      

		 }
       将可能抛出异常的语句放置在try 代码块中，用于检查
       try 后一定要跟着 catch 块，否则try 是没有用的；

   4.3  异常捕捉处理 (catch 语句(块)): 
         语法格式： catch (异常类型声明 [变量/对象])
                    {                      
                        //处理语句
		    }

	 try 后可以有无数个catch块，

	 
	   float fun(int  a, int b)
	   {
	       if(b == 0)
		   throw   b;      //抛出int类型的异常，异常数据为b；
	       return (float)a / b;
	   }

	   int main()
	   {
		scanf("%d%d",&a,&b);
		try
		{
		    fun(a,b);
		}
		catch (int e)
		{
		    处理异常
		}
		catch (float)
		{
		    处理异常
		}
		catch (const char*)
		{
		    处理异常
		}

		return 0;
	   }


## C++11新标准语法
一. C++内容拾遗
1. C++强制类型转换
   回顾： C语言强制类型转换：
             语法格式:   (目标类型) 表达式;
	  存在问题：
	       1.  过于简单粗暴,可以在任意类型之间转换,使得编译器很难判断转换的正确性；
	           char a;  char *p = &a;    int* q = (int*)p;
	       2.  C语言强制类型转换的语句在源代码中很难定位的，无法快速找到使用强制类型转换的语句，
	           但是强制类型转换这样的操作在实际的项目开发中是无法避免，所以C++引入了新的强制类型
		   转换的语法；
   C++语言强制类型转换(4种)：
       语法格式:  强制类型转换符<目标类型>(待转换的数据);

       1) static_cast
            注意： 1. 用于基础类型之间转换;
	           2. 用于具有继承关系的类对象之间  (只允许派生类对象转换为基类对象)
		   3. 用于具有继承关系的类对象指针之间
                         说明： 如果向上转换(派生类 -> 基类)    是安全的
			        如果向下转换(基类   -> 派生类)  是不安全的
	           4. static_cast 是不允许转换基础类型指针的；
       2) const_cast
              用于设置或者取消 const 属性限制的； 
	      只能应用于指针和引用之间
              
	      例子： const int a = 778;
                     int* p = const_cast<int*>(&a);
                     *p = 998;
	     注意：
	           *p 是无法修改a变量的值。
		   转换后的指针变量是无法操作原始数据的，而是操作了一份原始数据的内存拷贝。
       3)  dynamic_cast
             只能应用于具有继承关系的类对象指针和引用之间
             基类必须具有虚函数，dynamic_cast在内部转换时会进行运行时类型检查；
	     说明： 如果向上转换(派生类 -> 基类)    是安全的
			        如果向下转换(基类   -> 派生类) 系统会进行运行时类型检查，  
				如果dynamic_cast无法转换，则会返回空指针的；
				
       4)  reinterpret_cast
           只能应用于指针和引用之间,基础类型指针/引用转换
	   用于将整型变量转换为指针变量,或者将指针转换为能容纳指针的整型变量
	         
		    char *p = reinterpret_cast<char*>(new int(78));
                    int *q = reinterpret_cast<int*>(p);

                    int a = 9;
		    void* ptr = reinterpret_cast<void*>(a);
		    uint64_t  var = reinterpret_cast<uint64_t>(ptr);

2. C++11新标准语法(部分)
   2.1   C++11允许在类定义时给非静态常量数据成员初始化；
   2.2   C++11提供了变量，数组，对象统一的初始化方式；
           回顾：C语言中：
	          int        a   = 9;
		  int        p[] = {1,3,5,7};
		  struct stu s   = {10076,"张三",89.0f};
	   C++11 初始化方式:
	          int        a{9};
		  int        p[]{1,3,5,7};
		  struct stu s{10076,"张三",89.0f};
		  string     str{"hello"};
    2.3  自动类型推导
           1) auto  
	      例子：  auto  var = 89; 
	             等价于:  int var = 89;
                      auto  it = mp.begin();
		     等价于 map<int,string>::iterator  it = mp.begin();
	      注意：用auto在进行类型推导的时候往往待推导类型的变量是需要初始化；

	            例外：当auto应用于基于范围的for循环中，变量可以不用初始化

	   2) decltype 
	       例子：   int  a; 	                
                        decltype(a)  b;   <===>  int b;
    2.4  相关修饰符
          1) final
	      1.1  final用于类定义时，放置在类名之后,代表该类不能被继承；
	      1.2  final用于修饰一个虚函数,代表该虚函数不能被覆写(overide)；
	  2) default
	      作用：告诉编译器，当显式提供了相关的默认成员，让编译器再次提供默认成员。
              例子:
	                class A
			{
			    int x;
			public:
			    A() = default;
			    A(int a):x(a) {}
			};

			A  a;    //OK
	  3) delete
	       作用：告诉编译器，禁止某个成员。 
                        class A
			{
			    int x;
			public:
			    A() = default;
			    A(const A&) = delete;
			    A(int a):x(a) {}   // 转型构造
			};

			A  a;    //OK
			A  a2(a); //error
	  4)  override:
	       作用：是限定派生类中的函数是基类某虚函数的覆写，

	  5)  constexpr
	        作用类似于 const 关键字，与const 关键字的区别是 constexpr 应用于编译时，
		const 应用于运行时。

		const int  a = 89;        OK
		constexpr int  a = 89;    OK
	       
	        const int  a = getsize();        OK
		constexpr int  a = getsize();    fail

          6)  nullptr 
               作用: 用于表示空指针，NULL 本质是    (void*)0

   2.5  基于范围的for循环  (加强for循环)
        C++11标准新增的一种循环结构，语法格式：
	  
	  for(循环变量 : 数据序列)
	  {
	     //循环体
	  }

	  例子：    int a[] = {1,6,3,8,9,4,6};
		    for(int e : a)
		    {
			cout << e <<'\t';
		    }
		    cout << endl;

		    list<int>  l(a,a+sizeof(a)/sizeof(a[0]));
		    for(auto e : l)
		    {
			cout << e <<'\t';
		    }
		    cout << endl;

   2.6  Lamda表达式(匿名函数)	
         定义匿名函数的语法格式：
	    
	    [外部变量访问方式](形参列表)[mutable 异常声明 -> 返回类型]{
	       // 函数体语句
	    }

	    例子：  int  fun(int a)
		    {
		    }

		    [](int a)->int{
		    }
     
           外部变量访问方式:
	    []:   函数不接收任何外部变量的
	    [=]:  函数以值传递的方式接收任何外部变量
	    [&]:  函数以引用传递的方式接收任何外部变量
	    [&var,var2]:  函数以引用传递的方式接收var,值传递的方式接收var2，不接收其余任何外部变量
	    [&var,=]:  函数以引用传递的方式接收var,值传递的方式接收其余任何外部变量
	    [var,var2]: 函数以值传递的方式接收var1,var2,不接收其余任何外部变量
	    [this]:     将this指针以值传递的方式传入lamda函数；

    2.7  右值引用
	    左值(lvalue)： 表面上理解，出现在 = 左边的 "值"   (错误的理解)
	                   lvalue:(located value):  可被内存寻址的"值";
	    右值(rvalue):
	                   rvalue (readable value):  可被读取但无法内存寻址的"值"

	    常见的右值:  常量数据  , 函数的返回值, 临时对象...
	  
	  我们之前学习的引用，指的是左值引用；
	   例子： int    a = 9;
	          int  &ra = a;

          右值引用:  语法格式：
	             类型 &&  引用名 = 右值;
		     例子:  int &&ref_r = 89;

	  右值引用是无法直接引用左值；如果想引用左值，需要借助 std::move 函数将左值转换为右值后
	  建立右值引用。

	  Move语义： 简单理解.就是资源访问权的移交。

	  移动构造：
	  格式：  类名::类名(类名&&  对象)
		  {
		  }
	     
   2.8  智能指针(smart pointer)
        2.8.1  何谓智能指针?
	       本质上封装了指针的类对象，该类的对象可以像指针一样使用：
	2.8.2  智能指针的产生背景？
	       我们在项目开发过程中，经常对堆空间的使用往往忘记了堆空间的回收，造成内存泄露，
               我们就希望资源在不使用的时候可被自动回收。
	       我们考虑到类的析构函数可以在对象生命期结束时,自动回调，所以我们产生一个想法，将
	       指针放置在一个类内作为成员，在析构函数中对指针申请的堆内存进行回收。
	2.8.3  智能指针的实现;
	       1) 设计一个类，提供一个指针类型的数据成员；
	       2) 提供 -> , *  运算符重载函数;
	       3) 提供一个转换函数，将对象转换为bool类型的数据。
	       4) 必须提供析构函数，用于堆空间回收。

	                template<typename T> class smartPtr
			{
			private:
			    T   *ptr;
			public:
			    smartPtr()     {ptr = nullptr;}
			    smartPtr(T *p);
			    ~smartPtr();
			    T& operator*();
			    T* operator->();
			    T* get() const {return ptr;}
			    void reset(T* x)
			    {
			       if (ptr)
			           delete []ptr;
			       ptr = x;
			    }
			    operator bool();
			};
			template<typename T> 
			smartPtr<T>::smartPtr(T *p):ptr(p)
			{
			}
			template<typename T>
			smartPtr<T>::~smartPtr()
			{
			    cout << __FUNCTION__<<endl;
			    if(ptr)
				delete ptr;
			    ptr = nullptr;
			}
			template<typename T>
			T& smartPtr<T>::operator*()
			{
			    return *ptr;
			}
			template<typename T>
			T* smartPtr<T>::operator->()
			{
			     return ptr; 
			}
			template<typename T>
			smartPtr<T>::operator bool()
			{
			     return ptr != nullptr; 
			}

	 2.8.4  C++标准库提供的智能指针：
	        头文件： #include <memory>

		1.auto_ptr(C++98提供的，C++11标准及以上废弃)
		   注意：auto_ptr 在进行拷贝构造及赋值时，内部会发生资源访问权的移交，所以在
                         拷贝构造及赋值之后，原智能指针对象就无法再次访问资源，否则引起系统异常。

	        2.unique_ptr(C++11标准及以上 用来替换 auto_ptr)

		  用于替换 auto_ptr，主要是在unique_ptr基础上禁用了拷贝构造及赋值运算符重载函数；
		   
		  unique_ptr(const unique_ptr&) = delete;
		  unique_ptr& operator=(const unique_ptr&) = delete;

		3.shared_ptr
		   内部使用了资源的 "引用计数" 技术，既实现了深拷贝不造成资源的过多消耗问题，又解决了
		   浅拷贝引起的 double free 问题。

		   存在问题：当使用 shared_ptr 循环引用资源的时候，shared_ptr无法释放资源所占的空间的；

		4.weak_ptr
		   
                   weak_ptr 要搭配 shared_ptr 一起使用的，主要用于shared_ptr 循环引用资源的时候，shared_ptr无法释放资源所占的空间的；

		   weak_ptr 不会增加资源的引用计数，weak_ptr不能直接访问资源的，必须通过lock函数转换为
                   shared_ptr才能进行资源访问；

		   		       



	      