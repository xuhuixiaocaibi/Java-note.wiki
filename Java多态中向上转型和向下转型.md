我们都知道要想实现多态，必须满足的三点：
1.继承
2.重写
3.向上转型

向上转型：在多态中需要将子类的引用赋给父类对象，只有这样该引用才能够具备技能，调用父类的方法和子类的方法。通俗的说，就是将子类对象转为父类对象，以下是一个比较经典的案例：
public class Animal{
public void eat(){
System.out.println("动物吃东西。。。");
    }
}
public class Cat  extends Animal{
public void eat(){
System.out.println("我吃鱼。。。");
    }
}
public class  Dog extends  Animal{
public void eat(){
System.out.println("我吃骨头。。。");
    }
    public void run(){
        System.out.println("我会跑");
     }
   }
}

public static void main(String args[]){
Animal a=new Cat();  //向上转型
a.eat();

Animal =new Dog();
a.eat();
}

//结果：
//我吃鱼。。。
//我吃骨头。。。

这就是向上转型，Animal animal = new Cat();将子类对象Cat转化为父类对象Animal。这个时候animal这个引用调用的方法是子类方法。