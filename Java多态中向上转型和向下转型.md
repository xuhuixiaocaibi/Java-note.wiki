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

转型过程中需要注意的问题:
向上转型时，子类单独定义的方法会丢失。比如上面Dog类中定义的run方法，当animal引用指向Dog类实例时是访问不到run方法的，animal.run()会报错。
子类引用不能指向父类对象。Cat c = (Cat)new Animal()这样是不行的。