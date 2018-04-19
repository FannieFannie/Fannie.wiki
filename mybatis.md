1）通过Reader对象读取src目录下的mybatis.xml配置文件(该文本的位置和名字可任意)

2）通过SqlSessionFactoryBuilder对象创建SqlSessionFactory对象

3）从当前线程中获取SqlSession对象

4）事务开始，在mybatis中默认

5）通过SqlSession对象读取StudentMapper.xml映射文件中的操作编号，从而读取sql语句

6）事务提交，必写

7）关闭SqlSession对象，并且分开当前线程与SqlSession对象，让GC尽早 回收

sum:Reader

