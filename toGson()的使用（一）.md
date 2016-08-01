###  Article类
``````````````````````
 public class Article {
    private String title;
    private String url;
    private List<String> categories;
    private List<String> tags;
    // getters and setters
}
``````````````````````
###  GsonTest类

``````````````````````
public class ToGsonTest {
  public static void main(String[] args) {
    // 新建一个Gson对象
    Gson gson = new Gson();

    // 构建一个Article列表
    java.util.List<Article> articles = new java.util.LinkedList<Article>();
    articles.add(createArticle());
    articles.add(createArticle());
   
    // Java --> JSON
    // 第一种方式：泛型擦除 
    String json_no_generic = gson.toJson(articles);
    System.out.println("toJson: " + json_no_generic);

    // Java --> JSON
    // 第二种方式：记住泛型
    Type objType = new TypeToken<java.util.List<Article>>(){}.getType();
    String json_with_generic = gson.toJson(articles, objType);
    System.out.println("toJson: " + json_with_generic); 
  }

  private static Article createArticle(){
    Article article = new Article();
    article.setTitle("GSON - Java JSON Library");
    article.setUrl("http://1062593907.qzone.com");
    article.addCategory("Java");
    article.addTag("Java");
    article.addTag("GSON");
    article.addTag("JSON");
   
    return article;
  } 
}
``````````````````````

###  结果
> 其实两者结果是一样的

toJson:[{
     "title": "GSON - Java JSON Library",
     "url": "http://baidu.com",
     "categories": ["Java"],
     "tags": ["Java", "GSON", "JSON"]
 }, {
     "title": "GSON - Java JSON Library",
     "url": "http://baidu.com",
     "categories": ["Java"],
     "tags": ["Java", "GSON", "JSON"]
 }]
 
toJson:  [{
     "title": "GSON - Java JSON Library",
     "url": "http://baidu.com",
     "categories": ["Java"],
     "tags": ["Java", "GSON", "JSON"]
 }, {
     "title": "GSON - Java JSON Library",
     "url": "http://baidu.com",
     "categories": ["Java"],
     "tags": ["Java", "GSON", "JSON"]
 }]
 
###  补充：
1) **String com.google.gson.Gson.toJson(Object src)**

　　This method serializes the specified object into its equivalent Json representation. This method should be used when the specified object is not a generic type. This method uses Class.getClass() to get the type for the specified object, but the [getClass()](://!#) loses the generic type information because of the Type Erasure feature of Java. Note that this method works fine if the any of the object fields are of generic type, just the object itself should not be of a generic type. If the object is of generic type, use toJson(Object, Type) instead. If you want to write out the object to a Writer, use toJson(Object, Appendable) instead.

　　这个方法将指定的对象序列化成与其相对应的Json表达形式。这个方法使用的前提是指定对象不是一个泛型类。这个方法会使用Class.getClass()方法来获取指定对象的类型，但是因为Java本身的类型擦除特性的影响，getClass()方法将会忘记指定对象的泛型类型。注意，如果这个指定类中的fields是泛型类，这个方法并不会擦除它们，只是这个对象本身不能是一个带有泛型类型的类。如果对象是带有泛型的类，可以使用toJson(Object, Type)方法。如果你想要将这个对象的Json表达式写入流中去，可以是哟你哦个toJson(Object, Appendable)方法.

**Parameters:**

　**src**　the object for which Json representation is to be created setting for Gson(要转换成Json表达形式的对象)

**Returns:**

　Json representation of src. (src对象的Json表达形式)
 
2) **String com.google.gson.Gson.toJson(Object src, Type typeOfSrc)**

　　This method serializes the specified object, including those of generic types, into its equivalent Json representation.This method must be used if the specified object is a generic type. For non-generic objects, use toJson(Object) instead. If you want to write out the object to a Appendable, use toJson(Object, Type, Appendable) instead.

　　这个方法会序列化指定的对象，序列化也包括哪些泛型类型类在内，将它们序列化成相对应的Json表达形式。在指定类是泛型类的前提下，这个方法才能使用。对于非泛型对象，使用toJson(Object)方法。如果你想要将这个对象的Json表达形式写到某个流中去，使用toJson(Object,Type,Appendable)方法.

**Parameters:**

　**src**　the object for which JSON representation is to be created(要转换成Json表达形式的对象)

　**typeOfSrc**　The specific genericized type of src. You can obtain this type by using the com.google.gson.reflect.TypeToken class. For example, to get the type for Collection<Foo>, you should use: 

　　Type typeOfSrc = new TypeToken<Collection<Foo>>(){}.getType();

泛型化的指定类的泛型的类型。可以使用com.google.gson.reflect.TypeToken类来获取这个泛型类型.

比如说：要获得Collection<Foo>中的Foo类型，应该使用

　　Type typeOfSrc = new TypeToken<Collection<Foo>>(){}.getType();

**Returns:**　Json representation of src(返回src对象的Json表达形式)
