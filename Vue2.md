 

[TOC]



# Vue简介

## vue的特点

1. 采用**组件化**模式，提高代码复用率，且让代码更好维护
2. **声明式**编码，让编码人员无需直接操作DOM，提高开发效率

3. 使用虚拟DOM+ 优秀的Diff算法，尽量复用DOM节点







# Vue2



## 安装vue

### 直接用`<script>`引入

**认识vue**：

1. 想让vue工作，就必须创建一个vue实例，且要传入一个配置对象
2. root容器里的代码依然符合html规范，只不过混入了一些特殊的vue语法
3. root容器里的代码被称为【vue模板】
4. vue实例和容器是一一对应的
5. 真实开发只有一个vue实例，并且会配合着组件一起使用
6. {{xxx}}中的xxx要写js表达式，且xxx可以自动读取到data中的所有属性
7. 一旦data中的数据发生改变，那么页面中用到该数据的地方也会自动更新



区分: JS表达式 和 JS代码（语句）

1. 表达式：一个表达式会生成一个值，可以放在任何一个需要值的地方

   （1）a

   （2）a+b

   （3）demo(1)

   （4）x === y ? 'a' : 'b'

2. JS代码（语句）

   （1）if(){}

   （2）for(){}

```
VUE_BASIC
	01_初识vue
		初识vue.html
	JS
		vue.js
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>初识vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
    <!-- 准备一个容器 -->
     <div class="root">
        <h1>hello,{{name.toUpperCase()}},{{address}}</h1>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

        // 创建Vue实例
        new Vue({
            el:'.root',   // el 用于指定当前vue实例为哪个容器服务，值通常为css选择器字符串
            data:{        // data中用于存储数据，数据供el所指定的容器去使用，值暂时先写成一个对象
                name:'atguigu',
                address:'北京昌平'
            }
        })
    </script>
</body>
</html>
```





## 模板语法

### 插值语法

功能：用于解析标签体内容

写法：{{xxx}}，xxx是js表达式，且可以直接读取到data中的所有属性

### 指令语法

功能:用于解析标签（包括：标签属性、标签体属性、绑定事件...）

举例：`v-bind:href="xxx"`或简写为`:href='xxx'`，xxx同样要写js表达式，且可以直接读取data中所有的属性

备注：Vue中有很多的指令，且形式都是： v-???？

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h1>插值语法</h1>
        <h3>你好,{{name}}</h3>
        <hr />
        <h1>指令语法</h1>
        <a v-bind:href="url">云章论坛</a>
        <a :href="url">v-bind的简写</a>
        <a v-bind:href="school.url.toUpperCase()" x="'hello">点我去{{school.name}}学习</a>
    </div>
</body>

<script type="text/javascript">
    Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

    new Vue({
        el: '.root',
        data: {
            name: 'jack',
            url: 'http://www.CloudScript.club',
            school: {
                name: '云章论坛',
                url: 'http://www.CloudScript.club',
            }
        }
    })
</script>

</html>
```





## 数据绑定

### 单向绑定（v-bind）

数据只能从data流向页面

### 双向绑定（v-model）

数据不仅能从data流向页面，还可以从页面流向data

1. 双向绑定一般都应用在表单类元素上（如：input、select等）

2. `v-model：value`可以简写为`v-model`，因为`v-model`默认收集的就是value值

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div id="root">
        单项数据绑定：<input type="text" v-bind:value="name"><br>
        双向数据绑定：<input type="text" v-model:value="name">

        <!-- 简写形式 -->
        单项数据绑定：<input type="text" :value="name"><br>
        双向数据绑定: <input type="text" v-model="name">

        <!-- 如下代码是错误的，因为v-model只能应用在表单类元素（输入类元素）上 -->
        <h2 v-model:x="name">你好啊</h2>
    </div>
</body>

<script type="text/javascript">
    Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

    new Vue({
        el:'#root',
        data:{
            name:'atguigu'
        }
    })
</script>

</html>
```

 



## el与data的两种写法

### el的两种写法

1. new Vue时候配置el属性

```js
        new Vue({
            el:'.root',   
            data:{        
                name:'atguigu',
                address:'北京昌平'
            }
        })

```

2. 先创建vue实例，随后在通过`vm.$mount('#root')`指定el的值

```js
const v = new Vue({
    // el:'.root',   // 第一种写法
    data: {
        name: 'atguigu',
        address: '北京昌平'
    }
})
console.log(v)
vm.$mount('.root')  // 第二种写法
```

### data的两种写法

1. 对象式

```js
new Vue({
    el: '.root',
    // data第一种写法：对象式
    data: {
        name: "atguigu123"
    }
})

```

2. 函数式

```js
new Vue({
    // data第二种写法：函数式
    data: function () {
        console.log('@@@', this)   // 此处的this指向的是vue实例对象
        return {
            name: 'atguigu'
        }
    }
})
```

如何选择？

目前哪种写法都可以，以后学习到组件时，data必须使用函数式，否则会报错

一个重要的原则：

由vue管理的函数，一定不要写箭头函数，一旦写了箭头函数，this就不再是vue实例了





## MVVM模型

### M,V,VM定义

**M**：模型（Model）：对应data中的数据

**V**：视图（View）：模板

**VM**：视图模型（ViewModel）：Vue实例对象

**数据**经过**视图模型**放到**视图**上；页面有**数据**要改要映射回数据需要经过**视图模型**再去改**数据**

![image-20251124103633793](./img_vue/image-20251124103633793.png)

###  VM发现

1. data中所有的属性，最后都出现在vm身上
2. vm身上所有的属性 及 Vue原型上所有的属性，在Vue模板上都可以直接使用

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>初识vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        <h1>hello,{{name}}</h1>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

        const vm = new Vue({
            el:'.root',   
            data:{        
                name:'atguigu',
                address:'北京昌平'
            }
        })
        console.log(vm)
    </script>
</body>
</html>
```





## 数据代理

### 回顾Object.defineProperty方法

#### 数据描述符

```js
Object.defineProperty(person, 'age', {
  value: 19,           // 属性值
  enumerable: false,   // 是否可枚举（可遍历），默认false
  writable: false,     // 是否可修改，默认false
  configurable: false  // 是否可配置（可删除/修改描述符），默认false
});
```

#### 存取描述符

```js
Object.defineProperty(person, 'age', {
  get: function() {
    // 当读取属性时触发
    return number;
  },
  set: function(value) {
    // 当设置属性时触发
    number = value;
  },
  enumerable: false,   // 同样适用
  configurable: false  // 同样适用
});
```

1. **默认不可枚举**：通过此方法定义的属性默认不会在`for..in`循环或`Object.keys()`中出现
2. **响应式原理基础**：Vue 2.x等框架利用getter/setter实现数据响应式
3. **数据封装**：可以在getter/setter中添加验证、计算逻辑
4. **属性代理**：可以通过getter/setter将属性访问代理到其他变量（如示例中的`number`）

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>回顾Object.defineProperty方法</title>
</head>
<body>
    <script type="text/javascript">
        let number = 19
        let person = {
            name:"wjm",
            sex:'女'
        }

        Object.defineProperty(person,'age',{    // age是不可以枚举的，就是不可以遍历的
            // value:19,
            // enumerable:true,    // 控制属性是否可以枚举，默认是false
            // writable:true,      // 控制属性书否可以被修改，默认值为false
            // configurable:true,  // 控制属性是否可以被删除，默认值为false 

            // 当有人读取person的age属性时，get函数(getter)就会被调用，且返回值就是age的值
            // 每次访问age，都会触发get这个函数
            get:function(){
                console.log('有人读取了age属性')
                return number
            },
            // 当有人修改person的age属性时，set函数(setter)就会被调用，且会收到修改的具体值
            set(value){
                console.log('有人修改了age属性，且值是',value)
                number = value
            }
        })
        console.log(person)
    </script>
</body>
</html>
```

> 注意：`Object.defineProperty`只能对已存在的属性进行响应式处理，无法监测对象属性的新增和删除，这也是Vue 3迁移到Proxy的原因之一。





### 数据代理的定义

通过一个对象对另一个对象中属性的操作：读 / 写

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>数据代理的定义</title>
</head>
<body>
    <script type="text/javascript">
        let obj = {x:100}
        let obj2 = {y:200}

        Object.defineProperty(obj2,'x',{
            get(){
                return obj.x
            },
            set(value){
                obj.x = value
            }
        })
    </script>
</body>
</html>
```



### Vue的数据代理

#### 定义

通过vm对象来代理data对象中属性的操作（读 / 写）

#### 好处

更加方便的操作data中的数据

#### 基本原理

通过`Object.defineProperty()`把data对象中所有属性添加到vm上

为每一个添加到vm上的属性，都指定一个getter / setter

在getter / setter内部去操作（读 / 写）data中对应的属性

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>初识vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div id="root">
        <h1>学校名称：{{name}}</h1>
        <h1>学校地址：{{address}}</h1>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

        const vm = new Vue({
            el: '#root',
            data: {
                name: 'atguigu尚硅谷',
                address: '北京昌平'
            }
        }) 
    </script>
</body>

</html>
```

<img src="./img_vue/image-20251124161201056.png" alt="image-20251124161201056" style="zoom: 67%;" />





## 事件处理

### 事件的基本使用

1. 使用v-on:xxx 或 @xxx 绑定事件，其中xxx是事件名
2. 事件的回调需要配置在methods对象中，最终会在vm上
3. methods中配置的函数，不要用箭头函数！否则this指向的就不是vm了
4. methods中配置的函数，都是被Vue所管理的函数，this的指向是vm 或 组件实例对象
5. @click="demo" 和 @click="demo($event)" 效果一致，但后者可以传参

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>初识vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h1>欢迎来到{{name}}学习</h1>
        <!-- <button v-on:click="showInfo">点我提示信息</button> -->
        <button @click="showInfo1">点我提示信息1(不传参)</button>
        <button @click="showInfo2(66,$event)">点我提示信息2(传参)</button>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

        const vm = new Vue({
            el: '.root',
            data: {
                name: '尚硅谷',
            },
            methods: {           
                showInfo1(event) {
                    // console.log(event.target.innerText)
                    alert('同学你好！')
                    // console.log(this)   // 普通函数this指向是 vm （最好写普通函数），箭头函数this指向 window
                },
                showInfo2(number,event) {
                    console.log(number,event)
                    // console.log(event.target.innerText)
                    alert('同学你好！！')
                    // console.log(this)   // 普通函数this指向是 vm （最好写普通函数），箭头函数this指向 window
                }
            }
        })
    </script>
</body>

</html>
```



### 事件修饰符

1. prevent: 阻止默认事件（常用）；
2. stop: 阻止事件冒泡（常用）, 【如果是a链接跳转，修饰符可以连续写】；
3. once: 事件只触发一次（常用）；
4. capture: 使用事件的捕获模式；
5. self: 只有event.target是当前操作的元素时才触发事件；
6. passive: 事件的默认行为立即执行，无需等待事件回调执行完毕。

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>初识vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
    <style>
        * {
            margin-top: 15px;
        }

        .demo1 {
            height: 50px;
            background-color: #a6bbc5;
        }

        .box1 {
            padding: 5px;
            height: 70px;
            background-color: #5d6b72;
        }

        .box2 {
            padding: 5px;
            height: 50px;
            background-color: #4bacda;
        }
        .lis{
            width: 100px;
            height: 100px;
            background-color: #d17980;
            overflow: auto;
        }
        li{
            height: 100px;
        }
    </style>
</head>

<body>
    <div class="root">
        <h1>hello,欢迎来到{{name}}学习</h1>
        <!-- 阻止默认行为（常用） -->
        <a href="http://www.cloudscript.club" @click.prevent="showinfo">云章学习</a>

        <!-- 阻止冒泡 -->
        <div class="demo1" @click="showinfo">
            <!-- <button @click.stop="showinfo">点我提示信息</button> -->
            <a href="http://www.cloudscript.club"  @click.stop.prevent="showinfo">点我提示信息</a>  <!-- 如果是跳转a标签，修饰符可以连续写 -->>
        </div>

        <!-- 事件只触发一次 -->
        <button @click.once="showinfo">点我提示信息</button>

        <!-- 事件的捕获模式 -->
        <div class="box1" @click.capture="show(1)">
            div1
            <div class="box2" @click="show(2)">
                div2
            </div>
        </div>

        <!-- 当前操作的元素时才触发事件 -->
        <div class="demo1" @click.self="showinfo">
            <button @click="showinfo">点我提示信息</button>
        </div>

        <!-- 事件的默认行为立即执行，无需等待事件回调执行完毕。 -->
        <ul @scroll.passive="demo" @scroll="demo1" class="lis">
            <li></li>
            <li></li>
            <li></li>
            <li></li>
        </ul>

    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false // 阻止vue在启动时生成生产提示

        new Vue({
            el: '.root',
            data: {
                name: '云章',
            },
            methods: {
                showinfo(e) {
                    alert('欢迎来到云章论坛')
                    console.log(e.target)
                },
                show(msg) {
                    console.log(msg)
                },
                demo(){
                    for(let i = 1 ; i <10000 ; i++){
                        console.log('累坏了')
                    }
                    console.log('@')
                },
                demo1(){
                    console.log('1')
                }
            }
        })
    </script>
</body>

</html>
```

7. 系统修饰键组合

```html
<!-- 仅当ctrl被按下时触发 -->
<input @keyup.ctrl.enter="submit">

<!-- 精确修饰符（exactly） -->
<button @click.ctrl.exact="onCtrlClick">仅Ctrl</button>
<button @click.exact="onClick">无修饰符</button>
```

8. 自定义按键别名

```vue
// 全局注册
Vue.config.keyCodes.f1 = 112

// 组件中使用
<input @keyup.f1="handleF1">
```





### 键盘事件

配合`keyup` 和 `keydown`使用

1. vue中常用的按键别名

```
回车 => enter

删除 => delete（捕获“删除”和“退格”键）

退出 => esc

空格 => space

换行 => tab (按下tab键，用keyup就会直接切走，必须配合keydown去使用)

上 => up

下 => down

左 => left

右 => right
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        <h1>hello,{{name}}</h1>
        <input type="text" placeholder="按下回车键提示输入" @keyup.esc="showinfo">
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                name:'atguigu',
                address:'北京昌平'
            },
            methods:{
                showinfo(e){
                    // if(e.keyCode !== 13)return
                    console.log(e.target.value);
                    // console.log(e.key,e.keyCode)   // 获取键盘名称和键盘号
                }
            }
        })
    </script>
</body>
</html>
```

2. Vue未提供别名的按键，可以使用按键原始的key值去绑定，但注意要转为kebab-case（短横线命名）

3. 系统修饰键（用法特殊）：ctrl、alt、shift、meta
    (1). 配合`keyup`使用：按下修饰键的同时，再按下其他键，随后释放其他键，事件才被触发。
    (2). 配合`keydown`使用：正常触发事件。

4. 也可以使用keyCode去指定具体的按键（不推荐）

5. Vue.config.keyCodes.自定义键名 = 键码，可以去定制按键别名

```html
<body>
     <div class="root">
        <h1>hello,{{name}}</h1>
        <input type="text" placeholder="按下回车键提示输入" @keydown.ctrl="showinfo">
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                name:'atguigu',
                address:'北京昌平'
            },
            methods:{
                showinfo(e){
                    // if(e.keyCode !== 13)return
                    console.log(e.target.value);
                    // console.log(e.key,e.keyCode)   // 获取键盘名称和键盘号
                }
            }
        })
    </script>
</body>

```





## 计算属性 computed

### 定义

要用的属性不存在，要通过已有属性计算得来。

底层借助了 `Object.defineProperty` 方法提供的 getter 和 setter。

### 注意

计算属性本质上是一个函数，而函数如果没有返回值return语句，会默认返回`undefined`

### get 函数什么时候执行？

(1) 初次读取时会执行一次。（因为有缓存）
(2) 当依赖的数据发生改变时会被再次调用。

### 优势

与 methods 实现相比，内部有缓存机制（复用），效率更高，调试方便。

### 备注

1. 计算属性最终会出现在 vm 上，直接读取使用即可。
2. 如果计算属性要被修改，那必须用 set 函数去响应修改，且 set 中要引起计算时依赖的数据发生改变。



### 用三种方法做 姓名案例

1. 用插值语法实现

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>姓名案例—-插值语法实现</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        姓：<input type="text" v-model="firstname"><br>
        名：<input type="text" v-model="lastname"><br>
        全名：<span>{{firstname.slice(0,3)}}{{lastname}}</span>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                firstname:'王',
                lastname:'松月'
            }
        })
    </script>
</body>
</html>
```

2. 用methods语法实现

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2.姓名案例_methods实现</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        姓：<input type="text" v-model="firstname"><br>
        名：<input type="text" v-model="lastname"><br>
        全名：<span>{{fullname()}}</span>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                firstname:'王',
                lastname:'松月'
            },
            methods:{
                fullname(){
                    return this.firstname + this.lastname
                }
            }
        })
    </script>
</body>
</html>
```

3. 计算属性实现

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3.姓名案例_计算属性实现</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        姓：<input type="text" v-model="firstname"><br>
        名：<input type="text" v-model="lastname"><br>
        全名：<span>{{fullname}}</span>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        const vm = new Vue({
            el:'.root',   
            data:{        
                firstname:'王',
                lastname:'松月',
            },
            computed:{     // 计算属性
                fullname:{
                    // get有什么作用？当有人读取fullname时，get会被调用，且返回值就作为fullname的值
                    // get什么时候调用？1.初次读取fullname时，2.所依赖的数据发生变化时
                    get(){
                        console.log('get被调用了')
                        return this.firstname +'-'+ this.lastname
                    },

                    // set什么时候调用？当fullname被修改的时候
                    set(value){
                        console.log('set')
                        const arr = value.split('-')
                        this.firstname = arr[0]
                        this.lastname = arr[0] 
                    }
                }
            }
        })
    </script>
</body>
</html>
```

4. 计算属性的简写：只考虑读，不考虑改

（注意：在模板上填入的东西要看js代码中传入的到是什么）

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4.姓名案例_计算属性简写实现 copy 4</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        姓：<input type="text" v-model="firstname"><br>
        名：<input type="text" v-model="lastname"><br>
        全名：<span>{{fullname}}</span>    // 并不是传的函数，而是fullname这个函数执行完传入的值
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        const vm = new Vue({
            el:'.root',   
            data:{        
                firstname:'王',
                lastname:'松月',
            },
            computed:{     // 计算属性
                fullname(){
                    console.log('get被调用了')
                    return this.firstname + '-' + this.lastname
                }
            }
        })
    </script>
</body>
</html>
```

5. 用watch实现

（1）computed和watch之间的区别：

1. computed能完成的功能，watch都可以完成。
2. watch能完成的功能，computed不一定能完成，例如：watch可以进行异步操作。

（2）两个重要的小原则：

1. 所被Vue管理的函数，最好写成普通函数，这样this的指向才是vm或组件实例对象。
2. 所有不被Vue所管理的函数（定时器的回调函数、ajax的回调函数、Promise的回调函数等），最好写成箭头函数，这样this的指向才是vm或组件实例对象。

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>5.姓名案例_watch实现 copy</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        姓：<input type="text" v-model="firstname"><br>
        名：<input type="text" v-model="lastname"><br>
        全名：<span>{{fullname}}</span>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                firstname: '王',
                lastname: '松月',
                fullname: '王松月'
            },
            // 可以开启异步任务
            watch: {
                firstname(newValue) {
                    setTimeout(() => {
                        this.fullname = newValue + this.lastname
                    },1000)
                },
                lastname(newValue) {
                    this.fullname = this.firstname + newValue
                }
            }
        })
    </script>
</body>

</html>
```



## 监视属性 watch

1. 当被监视的属性变化时，回调函数自动调用，进行相关操作。
2. 监视的属性必须存在，才能进行监视！！

### 监视的两种写法

#### new Vue 时传入 watch 配置

```js
watch:{
    isHot:{
        immediate:true,   // 初始化时让handler调用
        // handler什么时候调用？当isHot发生改变的时候
        handler(newValue,oldValue){
            console.log('isHot被修改了',newValue,oldValue)
        }
    }
}, 

```

#### 通过 vm.$watch 监视

```js
vm.$watch('isHot', {
    immediate: true,   // 初始化时让handler调用
    // handler什么时候调用？当isHot发生改变的时候
    handler(newValue, oldValue) {
        console.log('isHot被修改了', newValue, oldValue)
    }
})
```

完整代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2.天气切换-监视属性 copy</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h1>今天天气很{{info}}</h1>
        <!-- 绑定事件的时候：@xxx='yyy' yyy可以写一些简答的语句 -->
        <!-- <button @click="isHot = !isHot">切换天气</button> -->
        <button @click="changeWeather">切换天气</button>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        const vm = new Vue({
            el: '.root',
            data: {
                isHot: true,
            },
            computed: {
                info() {
                    return this.isHot ? '炎热' : '凉爽'
                }
            },
            methods: {
                changeWeather() {
                    // 这里的意思就是点一下 如果isHot是true炎热 就取反 为false凉爽
                    this.isHot = !this.isHot
                }
            },
            // watch:{
            //     isHot:{
            //         immediate:true,   // 初始化时让handler调用
            //         // handler什么时候调用？当isHot发生改变的时候
            //         handler(newValue,oldValue){
            //             console.log('isHot被修改了',newValue,oldValue)
            //         }
            //     }
            // }, 

        })
        vm.$watch('isHot', {
            immediate: true,   // 初始化时让handler调用
            // handler什么时候调用？当isHot发生改变的时候
            handler(newValue, oldValue) {
                console.log('isHot被修改了', newValue, oldValue)
            }
        })

    </script>
</body>

</html>
```



### 监视属性简写

在不需要`immediate`,`deep`这几个属性的时候才简写

```js
// 简写
isHot(newValue,oldValue){
    console.log('isHot被修改了',newValue,oldValue)
}

```



### 深度监视deep

深度监视：

 （1）Vue中的watch默认不监测对象内部值的改变（一层）。

 （2）配置deep:true可以监测对象内部值改变（多层）。

备注：

 （1）Vue自身可以监测对象内部值的改变，但Vue提供的watch默认不可以！

 （2）使用watch时根据数据的具体结构，决定是否采用深度监视。

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2.天气切换-监视属性 copy</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h1>今天天气很{{info}}</h1>
        <!-- 绑定事件的时候：@xxx='yyy' yyy可以写一些简答的语句 -->
        <!-- <button @click="isHot = !isHot">切换天气</button> -->
        <button @click="changeWeather">切换天气</button>
        <hr>
        <h3>a的值是:{{numbers.a}}</h3>
        <h3>b的值是:{{numbers.b}}</h3>
        <button @click="numbers.a++">点我让a+1</button>
        <button @click="numbers.b++">点我让b+1</button>
        <button @click="numbers={a:666,b:888}">替换numbers</button>
        {{numbers.c.d.e}}
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        const vm = new Vue({
            el: '.root',
            data: {
                isHot: true,
                numbers:{
                    a:1,
                    b:1,
                    c:{
                        d:{
                            e:100
                        }
                    }
                }
            },
            computed: {
                info() {
                    return this.isHot ? '炎热' : '凉爽'
                }
            },
            methods: {
                changeWeather() {
                    // 这里的意思就是点一下 如果isHot是true炎热 就取反 为false凉爽
                    this.isHot = !this.isHot
                }
            },
            watch:{
                isHot:{
                    immediate:true,   // 初始化时让handler调用
                    // handler什么时候调用？当isHot发生改变的时候
                    handler(newValue,oldValue){
                        console.log('isHot被修改了',newValue,oldValue)
                    }
                },
                // 监视多级结构中某个属性的变化
                // 'numbers.a':{
                //     handler(){
                //         console.log('a被改变了')
                //     }
                // },
                numbers:{
                    // 监视多级结构中所有属性的变化
                    deep:true,
                    handler(){
                        console.log('number改变了')
                    }
                }

            }, 

        })

    </script>
</body>

</html>
```





## 绑定样式

### 绑定class样式

1. 写法: class="xx" xx可以是字符串、对象、数组。
2. 字符串写法适用于：类名不确定，要动态获取。
3. 对象写法适用于：要绑定多个样式，个数不确定，名字也不确定。
4. 数组写法适用于：要绑定多个样式，个数确定，名字也确定，但不确定用不用。

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <style>
        .basic {
            width: 400px;
            height: 100px;
            border: 1px solid rgb(78, 78, 114);
        }

        .happy {
            width: 400px;
            height: 100px;
            border: 2px unset #609;
        }

        .sad {
            width: 400px;
            height: 100px;
            background-color: rgb(248, 142, 216);
        }

        .normal {
            width: 400px;
            height: 100px;
            background-color: #6fadbd;
        }

        .atguigu1{
            width: 400px;
            height: 200px;
            border-radius: 20px;
        }
        .atguigu2{
            width: 400px;
            height: 200px;
            background-color: #59abda;
        }
        .atguigu3{
            width: 400px;
            height: 200px;
            border: 3px solid #887788;
        }
    </style>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <!-- 绑定class样式--字符串写法，适用于：样式的类名不确定，需要动态指定 -->
        <div class="basic" :class="mood" @click="changeMood">{{name}}</div>
        <br>
        <!-- 绑定class样式--数组写法，适用于：要绑定的样式个数不确定、名字也不确定 -->
        <div class="basic" :class="classArr">{{name}}</div>
        <br>
        <!-- 绑定class样式--对象写法，适用于：要绑定的央视个数确定、名字也确定，但要动态决定用不用 -->
        <div class="basic" :class="classObj">{{name}}</div>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        const vm = new Vue({
            el: '.root',
            data:{
                name:'尚硅谷',
                mood:'normal',
                classArr:['atguigu1','atguigu2','atguigu3'],
                classObj:{
                    atguigu1:true,
                    auguigu2:false
                }
            },
            methods:{
                changeMood(){
                    const arr = ['happy','dad','normal']
                    const index = Math.floor(Math.random()*3)
                    this.mood = arr[index]
                }
            }
        })
    </script>
</body>

</html>
```

### 绑定style样式

  1. :style="{fontSize: xxx}" 其中xxx是动态值。（对象写法）
  2. :style="[a,b]" 其中a、b是样式对象。（数组写法）

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <style>
        .basic {
            width: 400px;
            height: 100px;
            border: 1px solid rgb(78, 78, 114);
        }

        .happy {
            width: 400px;
            height: 100px;
            border: 2px unset #609;
        }

        .sad {
            width: 400px;
            height: 100px;
            background-color: rgb(248, 142, 216);
        }

        .normal {
            width: 400px;
            height: 100px;
            background-color: #6fadbd;
        }

        .atguigu1{
            width: 400px;
            height: 200px;
            border-radius: 20px;
        }
        .atguigu2{
            width: 400px;
            height: 200px;
            background-color: #59abda;
        }
        .atguigu3{
            width: 400px;
            height: 200px;
            border: 3px solid #887788;
        }
    </style>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <!-- 绑定class样式--字符串写法，适用于：样式的类名不确定，需要动态指定 -->
        <div class="basic" :class="mood" @click="changeMood">{{name}}</div>
        <br>
        <!-- 绑定class样式--数组写法，适用于：要绑定的样式个数不确定、名字也不确定 -->
        <div class="basic" :class="classArr">{{name}}</div>
        <br>
        <!-- 绑定class样式--对象写法，适用于：要绑定的央视个数确定、名字也确定，但要动态决定用不用 -->
        <div class="basic" :class="classObj">{{name}}</div>
        <br>
        
        <!-- 绑定style样式--对象写法 -->
        <div class="basic" :style="styleObj">{{name}}</div>   <!-- 常用 -->>
        <br>
        <div class="basic" :style="[styleObj,styleObj2]">{{name}}</div>
        <br>
        <!-- 绑定style样式--数组写法 -->
        <div class="basic" :style="styleArr">{{name}}</div>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        const vm = new Vue({
            el: '.root',
            data:{
                name:'尚硅谷',
                mood:'normal',
                classArr:['atguigu1','atguigu2','atguigu3'],
                classObj:{
                    atguigu1:true,
                    auguigu2:false
                },
                styleObj:{
                    fontSize:'40px',
                    color:'red'
                },
                styleObj2:{
                    backgroundColor:'orange'
                },
                styleArr:[
                    {
                        fontSize:'40px',
                        color:'blue',
                    },
                    {
                        backgroundColor:'grey'
                    }
                ]
            },
            methods:{
                changeMood(){
                    const arr = ['happy','dad','normal']
                    const index = Math.floor(Math.random()*3)
                    this.mood = arr[index]
                }
            }
        })
    </script>
</body>

</html>
```





## 条件渲染

### v-if  不展示元素移除

**写法:**

 	(1) `v-if="表达式"`
 	(2)` v-else-if="表达式"`
 	(3)` v-else="表达式"`

 **适用于**：切换频率较低的场景。

 **特点**：不展示的DOM元素直接被**移除**。

 **注意**：`v-if`可以和`v-else-if`、`v-else`一起使用，但要求结构不能被“打断”。

```html
<!-- 使用v-if做条件渲染：切换频率不高 -->
<h2 v-if="false">欢迎来到{{name}}</h2>
<h2 v-if="1 === 1">欢迎来到{{name}}</h2>

<!-- v-else和v-else-if -->
<div v-if="n === 1">Angular</div>
<div v-else-if="n === 2">React</div>
<div>@</div>
<div v-else-if="n === 3">Vue</div>
<div v-else="n === 4">JavaScript</div>

<!-- v-if与template的配合使用 -->
<template v-show="n===1">
    <h2>Nihao</h2>
    <h2>云章论坛</h2>
    <h2>北京</h2>
</template>
```



### v-show 不展示样式隐藏

**写法**：`v-show="表达式"`

 	适用于：切换频率较高的场景。
 	
 	特点：不展示的DOM元素未被移除，仅仅是使用样式**隐藏**掉

**备注**：使用`v-if`时，元素可能无法获取到，而使用`v-show`一定可以获取到。

```html
<!-- 使用v-show做条件渲染：切换频率高用 -->
<h2 v-show="true">欢迎来到{{name}}</h2>
<h2 v-show="1 === 1">欢迎来到{{name}}</h2>
```



源代码：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>条件渲染</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h2>当前的n值是:{{n}}</h2>
        <button @click="n++">点我n+1</button>
        <!-- 使用v-show做条件渲染：切换频率高用 -->
        <!-- <h2 v-show="true">欢迎来到{{name}}</h2>
        <h2 v-show="1 === 1">欢迎来到{{name}}</h2> -->

        <!-- 使用v-if做条件渲染：切换频率不高 -->
        <!-- <h2 v-if="false">欢迎来到{{name}}</h2>
        <h2 v-if="1 === 1">欢迎来到{{name}}</h2> -->

        <!-- v-else和v-else-if -->
        <!-- <div v-if="n === 1">Angular</div>
        <div v-else-if="n === 2">React</div>
        <div>@</div>
        <div v-else-if="n === 3">Vue</div>
        <div v-else="n === 4">JavaScript</div> -->

        <!-- v-if与template的配合使用 -->
        <template v-show="n===1">
            <h2>Nihao</h2>
            <h2>云章论坛</h2>
            <h2>北京</h2>
        </template>

    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        const vm = new Vue({
            el: '.root',
            data: {
                name: '云章论坛',
                n:0
            }
        })
    </script>
</body>

</html>
```





## 列表渲染 v-for

### 基本列表

1. 用于展示列表数据

2. 语法：`v-for="(item, index) in xxx" :key="yyy"` ；例如：`v-for="(p,index) of filPersons" :key="p.id"`，

   例如：`<ItItem v-for="todoObj in todos" :key="todoObj.id"/>`

   ​		【item：当前正在**遍历**的数组元素。

   ​			index：当前元素在数组中的索引位置（从0开始计数）

   ​			xxx：要遍历的数据源，通常是数组（必须是可迭代对象）

   ​			yyy：元素的唯一标识符（key）】

3. 可遍历：数组、对象、字符串（用的很少）、指定次数（用的很少）

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <!-- 遍历数组 -->
        <h2>人员列表(遍历数组)</h2>
        <ul>
            <li v-for="(p,index) of persons" :key="index">
                {{p.name}}-{{p.age}}
            </li>
        </ul>

        <!-- 遍历对象 -->
        <h2>汽车信息(遍历对象)</h2>
        <ul>
            <li v-for="(value,key) of car" :key="k">
                {{k}}-{{value}}
            </li>
        </ul>

        <!-- 遍历字符串 -->
        <h2>测试遍历字符串</h2>
        <ul>
            <li v-for="(char,key) of str" :key="index">
                {{char}}-{{value}}
            </li>
        </ul>

        <!-- 遍历指定次数 -->
        <h2>测试遍历指定次数</h2>
        <ul>
            <li v-for="(number,index) of 5" :key="index">
                {{index}}-{{number}}
            </li>
        </ul>

    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                persons: [
                    { id: '001', name: '123', age: 19 },
                    { id: '002', name: '456', age: 20 },
                    { id: '003', name: '789', age: 18 }
                ],
                car: {
                    name: '奥迪A8',
                    price: '70万',
                    color: '黑色'
                },
                str:'hello'
            }
        })
    </script>
</body>

</html>
```



### key的原理

<img src="./img_vue/image-20251125164903333.png" alt="image-20251125164903333" style="zoom: 67%;" />

1. 虚拟DOM中key的作用：

    key是虚拟DOM对象的标识，当状态中的数据发生变化时，Vue会根据【新数据】生成【新的虚拟DOM】，随后Vue进行【新虚拟DOM】与【旧虚拟DOM】

   的差异比较，比较规则如下：

2. 对比规则：
    (1) 旧虚拟DOM中找到了与新虚拟DOM相同的key：

    ① 若虚拟DOM中内容没变，直接使用之前的真实DOM！
    ② 若虚拟DOM中内容变了，则生成新的真实DOM，随后替换掉页面中之前的真实DOM。

​		(2) 旧虚拟DOM中未找到与新虚拟DOM相同的key：
 		创建新的真实DOM，随后渲染到页面。

3. 用index作为key可能会引发的问题：

   (1) 若对数据进行：逆序添加、逆序删除等破坏顺序操作；
    								会产生没有必要的真实DOM更新 => 界面效果没问题，但效率低。

​		(2) 如果结构中还包含输入类的DOM：
​										 会产生错误DOM更新 => 界面有问题。

4. 开发中如何选择key？

​		(1) 最好使用每条数据的唯一标识作为key，比如id、手机号、身份证号、学号等唯一值。

​		(2) 如果不存在对数据的逆序添加、逆序删除等破坏顺序操作，仅用于渲染列表用于展示，使用index作为key是没有问题的。

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <!-- 遍历数组 -->
        <h2>人员列表(遍历数组)</h2>
        <button @click="add">添加一个150</button>
        <ul>
            <li v-for="(p,index) of persons" :key="p.id">
                {{p.name}}-{{p.age}}
                <input type="text">
            </li>
        </ul>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                persons: [
                    { id: '001', name: '123', age: 19 },
                    { id: '002', name: '456', age: 20 },
                    { id: '003', name: '789', age: 18 }
                ],
            },
            methods:{
                add(){
                    const p = {id:'004',name:'150',age:40}
                    this.persons.unshift(p)
                }
            }
        })
    </script>
</body>

</html>
```



### 列表过滤 filter

#### watch实现

```js
data: {
  filPersons: []  // 需要额外定义过滤后的数组
},
watch: {
  keyWord: {
    immediate: true,  // 立即执行一次handler
    handler(val) {
      this.filPersons = this.persons.filter(p => {
        return p.name.indexOf(val) !== -1;
      });
    }
  }
}
```

- **响应机制**：通过监听`keyWord`变化触发过滤操作
- **初始渲染**：需要设置`immediate: true`确保初始加载时执行过滤
- **数据流**：手动维护`filPersons`数组，将过滤结果赋值给该属性
- **适用场景**：需要执行异步操作或复杂逻辑时更合适

#### 计算属性实现（优先使用）

```js
computed: {
  filPersons() {
    return this.persons.filter(p => {
      return p.name.indexOf(this.keyWord) !== -1;
    });
  }
}
```

- **响应机制**：基于依赖的响应式更新（自动追踪`keyWord`和`persons`）
- **缓存机制**：计算结果会被缓存，仅当依赖变化时重新计算
- **代码简洁**：无需额外定义数据属性，声明式写法更直观
- **适用场景**：纯数据转换、简单过滤/排序等同步操作

#### 核心对比

| 特性         | watch实现              | 计算属性实现       |
| ------------ | ---------------------- | ------------------ |
| **代码量**   | 较多（需额外数据属性） | 更简洁             |
| **初始渲染** | 需`immediate: true`    | 自动执行           |
| **性能**     | 每次变化都执行         | 依赖不变时使用缓存 |
| **可读性**   | 逻辑分散               | 集中声明式表达     |
| **适用场景** | 异步操作/复杂逻辑      | 纯数据转换         |
| **数据流**   | 手动赋值               | 自动更新           |

源代码：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4.列表过滤_计算属性实现 copy</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h2>人员列表(遍历数组)</h2>
        <input type="text" placeholder="请输入名字：" v-model="keyWord">
        <ul>
            <li v-for="(p,index) of filPersons" :key="p.id">
                {{p.name}}-{{p.age}}-{{p.sex}}
            </li>
        </ul>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                keyWord: '',
                persons: [
                    { id: '001', name: '马冬梅', age: 19, sex: '女' },
                    { id: '002', name: '周冬雨', age: 20, sex: '女' },
                    { id: '003', name: '周杰伦', age: 18, sex: '男' },
                    { id: '004', name: '温兆伦', age: 22, sex: '男' }
                ],
            },
            computed: {
                filPersons() {
                    return this.persons.filter((p) => {
                        return p.name.indexOf(this.keyWord) !== -1
                    })
                }
            }
        })
    </script>
</body>

</html>
```



### 列表排序

#### 多阶段数据处理

计算属性中**链式处理**数据：

1. **先过滤**：创建新数组（不影响原始数据）
2. **再排序**：在过滤结果上操作
3. **最后返回**：完整处理后的数组

> **重要原则**：始终在副本上操作，避免直接修改原始数据

#### 智能排序条件判断

```js
if (this.sortType) { ... }
```

- 仅当需要排序时（sortType非0）才执行排序
- 原始顺序（sortType=0）时跳过排序步骤，提升性能

#### 数字排序原理

- 通过差值正负决定元素位置
  - 正数：b排在a前
  - 负数：a排在b前
  - 零：保持原顺序
- **动态切换**：通过三元表达式根据sortType切换排序方向

源代码：

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4.列表过滤_计算属性实现 copy</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h2>人员列表(遍历数组)</h2>
        <input type="text" placeholder="请输入名字：" v-model="keyWord">
        <button @click="sortType = 2">年龄升序</button>
        <button @click="sortType = 1">年龄降序</button>
        <button @click="sortType = 0">原顺序</button>
        <ul>
            <li v-for="(p,index) of filPersons" :key="p.id">
                {{p.name}}-{{p.age}}-{{p.sex}}
            </li>
        </ul>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                keyWord: '',
                sortType:0,  // 0原顺序，1降序，2升序
                persons: [
                    { id: '001', name: '马冬梅', age: 19, sex: '女' },
                    { id: '002', name: '周冬雨', age: 20, sex: '女' },
                    { id: '003', name: '周杰伦', age: 18, sex: '男' },
                    { id: '004', name: '温兆伦', age: 22, sex: '男' }
                ],
            },
            computed: {
                filPersons() {
                    // 过滤功能：关键词搜索
                    const arr = this.persons.filter((p) => {
                        return p.name.indexOf(this.keyWord) !== -1
                    })
                    // 判断一下是否需要排序
                    if(this.sortType){
                        arr.sort((a,b)=>{
                            //函数体
                            return this.sortType === 1 ? b.age-a.age : a.age-b.age 
                        })
                    }
                    return arr     // 必须返回处理后的数组：在计算属性中创建的 arr 变量只在函数内部有效
								   // 没有 return 语句，这个处理后的数组在函数外部完全不可见
                                   // 模板中引用的 filPersons 将是 undefined
                }
            }
        })
    </script>
</body>

</html>
```





## vue数据监测

原理：vue会监视data中所有层次的数据

### 监测对象的数据

通过setter实现监视，且要在new Vue时就传入监测的数据

对象中后追加的属性，Vue默认不做响应式处理（视图跟随数据变化而变化）

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>8_vue的监测数据的原理</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <script type="text/javascript">
        let data = {
            name: '云章论坛',
            address: '保定'
        }

        // 创建一个监视的实例对象，用于监视data中属性的变化
        const obs = new Observer(data)
        console.log(obs)

        // 准备一个vm实例对象
        let vm = {}
        vm._data = data = obs

        function Observer(obj) {
            // 汇总对象中所有的属性形成一个数组
            const keys = Object.keys(obj)
            // 遍历
            keys.forEach((k) => {
                Object.defineProperty(this, k, {
                    get() {
                        return obj[k]
                    },
                    set(val){
                        console.log(`${k}被改了，我要去解析模板，生成虚拟DOM...我要开始忙了`)
                        obj[k] = val
                    }
                })
            });
        }
    </script>
</body>

</html>
```

**局限性：**

- 无法检测对象属性的添加或删除（需使用`Vue.set`/`this.$set`）
- 无法检测数组索引的直接修改（需使用数组变异方法）
- 初始化时需要递归遍历所有属性，性能开销大



#### vue.set的使用

如需给后添加的属性做响应式（视图跟随数据变化而变化），请使用如下**API**：

1. `Vue.set(target, propertyName/index.value)`    

    例如：添加性别 `Vue.set(vm._data.student,'sex','女')`   /  也可以写成 `Vue.set(vm.student,'sex','女')`

2. `vm.$set(target, propertyName/index.value)其中vm是vue实例中的this`

   例如：添加性别 `Vm.$set(vm._data.student,'sex','男') `   /  也可以写成 `Vm.$set(vm.student,'sex','男')`





### 监测数组的数据

通过包裹数组更新元素的方法实现，本质就是做了两件事：

（1）调用原生对应的方法对数组进行更新

（2）重新解析模板，进而更新页面

#### 数组的变更方法

Vue将被侦听的数组的变更方法进行了包裹，所以他们也将会发现图更新，这些被包裹过的方法包括：

```
push()

pop()

shift()

unshift()

splice()

sort()

reverse()
```

> 特别注意：Vue.set() 和 vm.$set() 不能给vm或vm的根数据对象添加属性！！！





### 收集表单数据

若：`<input type="text"/>`，则v-model收集的是value值，用户输入的就是value值。

若：`<input type="radio"/>`，则v-model收集的是value值，且要给标签配置value值。

若：`<input type="checkbox"/>`

1. 没有配置input的value属性，那么收集的就是checked（勾选 or 未勾选，是布尔值）
2. 配置input的value属性： (1) v-model的初始值是非数组，那么收集的就是checked（勾选 or 未勾选，是布尔值） (2) v-model的初始值是数组，那么收集的就是value组成的数组

v-model的三个修饰符：

- lazy：失去焦点再收集数据
- number：输入字符串转为有效的数字
- trim：输入首尾空格过滤





## 过滤器

定义：对要显示的数据进行特定格式化后再显示（适用于一些简单逻辑的处理）。

### 语法

1. 注册过滤器：Vue.filter(name, callback) 或 new Vue{filters:{}}
2. 使用过滤器：{{ xxx | 过滤器名}} 或 v-bind:属性 = "xxx | 过滤器名"

### 备注

1. 过滤器也可以接收额外参数、多个过滤器也可以串联
2. 并没有改变原本的数据，是产生新的对应的数据

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
    <script type="text/javascript" src="../JS/dayjs.min.js"></script>
</head>

<body>
    <div id="root">
        <h2>显示格式化后的时间</h2>
        <hr>
        <!-- 计算属性实现 -->
        <h2>现在是：{{fmtTime}}</h2>
        <hr>
        <!-- methods实现 -->
        <h2>现在是：{{getfmtTime()}}</h2>
        <!-- 过滤器实现 -->
        <h2>现在是：{{time | timeformater('YYYY-MM-DD') | mySlice}}</h2>
        <!-- 过滤器实现（传参） -->
        <h2 x="msg | mySlice">尚硅谷</h2>
    </div>

    <div id="root2">
        <h2>{{msg | mySlice}}</h2>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false
        // 全局的过滤器
        Vue.filter('mySlice',function(value){
            return value.slice(0,4)
        })

        new Vue({
            el: '#root',
            data: {
                time: 1733423434223,  // 时间戳
                msg:'你好尚硅谷'
            },
            computed: {
                fmtTime() {
                    return dayjs(this.time).format('YYYY-MM-DD HH:mm:ss')
                },
            },
            methods: {
                getfmtTime() {
                    return dayjs(this.time).format('YYYY-MM-DD HH:mm:ss')
                },
            },
            filters:{
                timeformater(value,str){
                    // console.log('@',value)
                    return dayjs(value).format(str)
                },
                mySlice(value){
                    // console.log('@',value)
                    return value.slice(0,4)
                }
            }
        })

        new Vue({
            el:'#root2',
            data:{
                msg:'Hello,arguigu'
            }
        })

    </script>

</body>

</html>
```





## 内置指令

### `v-bind `：单向数据绑定

可简写为 :xxx

- **作用**：单向数据绑定（从数据 → 视图）。
- **特点**：动态绑定 HTML 属性（如 `src`、`class`、`style`）。
- **简写**：`:`（例如 `:href="url"`）。



###  `v-model `：双向数据绑定

- **作用**：**双向数据绑定**（数据 ↔ 视图）。
- **场景**：表单元素（`input`、`textarea`、`select`）。
- **原理**：自动同步用户输入与数据。

 

### `v-for `：遍历数组/对象/字符串

- **作用**：遍历渲染列表。
- **支持类型**：数组、对象、字符串。
- **关键点**：必须添加 `:key` 属性（唯一标识，提升渲染性能）。

 

### `v-on `：绑定事件监听，可简写为@

- **作用**：绑定事件监听器（如点击、输入）。
- **简写**：`@`（例如 `@click="handleClick"`）。
- **事件修饰符**：`.stop`、`.prevent` 等（例如 `@click.stop`）。



###  `v-if ` / `v-else`：条件渲染

- **作用**：**条件渲染**（根据表达式真假动态增删 DOM 节点）。
- 特点
  - `v-if` 为 `false` 时，元素**不会渲染到 DOM**。
  - `v-else` 必须紧接在 `v-if` 后使用。
- **适用场景**：条件不常变化时（切换开销大）。
- **v-if**：真：渲染；假：彻底移除



###  `v-show` ：条件渲染

- **作用**：条件渲染（通过 CSS `display` 控制显隐）。
- **特点**：元素**始终存在于 DOM**，仅切换可见性。
- **适用场景**：频繁切换显隐时（性能优于 `v-if`）。



###  `v-text`：渲染文本内容

		1. 作用：向其所在的节点中渲染文本内容
		1. 与插值语法的区别：v-text会替换掉节点中的内容

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>1.v-text</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        <h1>{{name}}</h1>
        <div v-text="name"></div>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                name:'atguigu',
            }
        })
    </script>
</body>
</html>
```



### `v-html `：**HTML 代码** 渲染

**基础作用**：将数据作为 **HTML 代码** 渲染（而非普通文本）。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2.v-html</title>
    <!-- 引入vue -->
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>
<body>
     <div class="root">
        <div v-html="str"></div>
     </div>

    <script type="text/javascript">
        Vue.config.productionTip = false 

        new Vue({
            el:'.root',   
            data:{        
                 str:'<h3>你好啊！</h3>'
            }
        })
    </script>
</body>
</html>
```

**XSS 高危风险**：

严重注意：v-html 有安全性问题！！！

(1) 在网站上动态渲染任意 HTML 是非常危险的，容易导致 XSS 攻击。

(2) 一定要在可信的内容上使用 v-html，永不要用在用户提交的内容上！

若 `str` 包含用户输入（如评论、富文本），**极易被注入恶意脚本**（例如 `<img src=x onerror=stealCookies()>`）。

**解决方案**：

1. 仅对**完全可信的内容**使用（如 CMS 后台录入的已消毒内容）。

2. 使用第三方库（如 DOMPurify）消毒：

```js
import DOMPurify from 'dompurify';
this.safeHtml = DOMPurify.sanitize(untrustedHtml);
```



**Vue编译限制：**

- `v-html` 内部的 **Vue 指令不会生效**（Vue 不会编译动态插入的 HTML）。
- 事件需通过原生方式绑定（如 `@click` 无效，改用 `onclick`）。



### `v-cloak `：解决**页面闪烁问题**

**基础作用**：解决**页面闪烁问题**（未编译的 `{{ }}` 模板短暂显示）。

```html
<div v-cloak>{{ message }}</div>
<style>[v-cloak] { display: none; }</style>
```

**工作原理**:

Vue 编译完成前，元素会保留 `v-cloak` 属性 → CSS 隐藏元素 → 编译完成后自动移除属性 → 内容显示。

**SPA 优化场景**:

搭配 **骨架屏（Skeleton Screen）**：

```js
[v-cloak] + .skeleton { display: block; } /* 编译时显示骨架 */
[v-cloak] { display: none; }             /* 编译后隐藏骨架 */
```

**Webpack 项目替代方案**:

使用 `vue-cli` 生成的项目默认通过 CSS 模块化处理，通常无需手动添加 `v-cloak`。



### `v-once`：仅渲染一次

**基础作用**：元素/组件**仅渲染一次**，后续数据变化不再更新（静态内容优化）。

`v-once`所在节点在初次动态渲染后，就是为静态内容了，

以后数据的改变不会引起v-once所在结构的更新，可以用于优化性能 

```html
<span v-once>This will never change: {{ msg }}</span>
```

**性能优化价值**：

- 适用于**大量静态内容**（如帮助文档、固定导航栏），减少 Virtual DOM diff 开销。
- 在大型列表中，对不变的项使用可提升 20%+ 渲染性能（实测数据）。

**子组件穿透**：

若用于组件（`<my-component v-once/>`），**整个子组件树**变为静态，即使子组件内部数据变化也不会更新。

**陷阱警告**：

与`v-for`结合时，必须显式指定 `key`，否则 Vue 无法追踪静态节点：

```js
<li v-for="(item, index) in list" v-once :key="index">{{ item }}</li>
```



### `v-pre` ：直接显示原始内容

**基础作用**：**跳过其所在节点的编译过程**，可利用他跳过：没有使用指令语法、没有使用插值语法的节点，会加快编译。直接显示原始内容（包括 `{{ }}` 语法）。

```html
<span v-pre>{{ 这不会被编译 }}</span> <!-- 显示原文本 -->
```

**深度性能优化**

- 跳过整个子树的编译（包括指令、事件、插值），适用于**超大静态区块**（如文档页、法律条款）。
- 在 10k+ 节点页面中，可减少 30% 初始渲染时间（Vue 2.6+ 优化）。

**文档场景黄金组合**

```vue
<pre v-pre>
  <code>
    {{ 这里展示Vue模板语法示例 }}
    <div v-if="show">不会被编译</div>
  </code>
</pre>
```

**关键限制**：

- `v-pre` 元素**内部所有 Vue 特性失效**（包括 `v-if`/`v-for`），仅作纯静态内容使用。
- 不能与 `v-once` 叠加（二者作用冲突）。





## 自定义指令 directives

### 定义

自定义指令是Vue提供的API，允许开发者注册自己的指令，用于对普通DOM元素进行底层操作。当标准指令(v-if, v-show, v-model等)无法满足需求时，自定义指令提供了直接操作DOM的能力。

- 以`v-`开头的特殊属性
- 本质上是可重用的DOM操作逻辑
- 提供对元素生命周期的钩子函数

一个自定义指令由一个包含类似组件生命周期钩子的对象来定义。

### 使用场景

- 需要直接操作DOM时
- 封装可重用的DOM操作逻辑
- 在元素插入、更新、销毁等生命周期阶段执行特定操作

> **学习提示**：先问自己"这个功能是否必须直接操作DOM？"，如果不是，优先考虑其他Vue特性。

**简单的自定义指令案例**：
定义一个v-big指令，和v-text功能类似，但会把绑定的数值放大10倍

定义一个v-fbind支流那个，和b-bind功能类似，但可以让索契绑定的input元素默认获取焦点

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>自定义属性</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <!-- 定义一个v-big指令，和v-text功能类似，但会把绑定的数值放大10倍 -->
    <div class="root">
        <h1>当前的n值是:<span v-text="n"></span></h1>
        <hr>
        <h1>放大10倍后的n值是: <span v-big="n"></span></h1>
        <button @click="n++">点击n+1</button>
        <hr>
        <!-- 定义一个v-fbind支流那个，和b-bind功能类似，但可以让索契绑定的input元素默认获取焦点 -->
        <input type="text" v-fbind:value="n">
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        new Vue({
            el: '.root',
            data: {
                n: 1
            },
            directives: {
                // big函数何时会被调用？1. 指令与元素成功绑定时(一上来)；2.指令所在的模板被重新解析时
                big(element, binding) {
                    element.innerText = binding.value * 10
                    console.log(element, binding.value)
                },
                fbind: {
                    // 指令与元素成功绑定时被调用
                    bind(element, binding) {
                        element.value = binding.value
                    },
                    // 指令所在元素被插入页面时
                    inserted(element, binding) {
                        element.focus()
                    },
                    // 指令所在的模板被重新解析时
                    update(element, binding) {
                        element.value = binding.value
                        element.focus()
                    }
                }
            }
        })
    </script>
</body>

</html>
```





## Vue2 生命周期

### 理解

1. **生命周期**又称为**生命周期回调函数**、**生命周期函数**、**生命周期钩子**（钩子：vue在需要某个函数的时候，像用钩子一样的把他勾出来）
2. 是什么：Vue在关键时刻帮我们调用的一些特殊名称的函数
3. 生命周期函数的名字不可更改，但函数的具体内容时程序员根据需求编写的
4. this指向：生命周期函数中的this指向是vm或组件实例对象

Vue2 的生命周期

- 创建阶段：beforeCreate、created
- 挂载阶段：beforeMount、mounted
- 更新阶段：beforeUpdate、updated
- 销毁阶段：beforeDestroy、destroyed

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>1.引出生命周期</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <h1 :style="{opacity}">hello,云章论坛</h1>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false   // 阻止vue在启动时生成生产提示

        new Vue({
            el: '.root',
            data: {
                opacity: 1
            },
            methods: {

            },
            mounted() {    // 挂载,vue完成模板的解析并把初始真实的DOM元素放入页面后（挂载完毕）调用mounted
                console.log('mounted' )
                setInterval(() => {
                    this.opacity -= 0.01
                    if (this.opacity <= 0) this.opacity = 1
                }, 16)
            }
        })

        // 通过外部的定时器实现（不推荐）
        // setInterval(() => {
        //     vm.opacity -= 0.01
        //     if(vm.opacity <= 0) vm.opacity = 1
        // },16)
    </script>
</body>

</html>
```



### 生命周期钩子表格

| 阶段           | 钩子函数      | 触发时机                                                     | 特点/可访问内容                           | 常见用途                                                     | 注意事项                                   |
| -------------- | ------------- | ------------------------------------------------------------ | ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------ |
| **创建阶段**   | beforeCreate  | 实例刚被创建，数据观测和事件/侦听器还未初始化                | 不能访问 data、methods 和 DOM             | 一般很少使用                                                 | -                                          |
|                | created       | 实例创建完成，数据观测已完成，属性和方法已设置，但 DOM 还未生成 | 可以访问 data 和 methods，但不能访问 DOM  | 1. 初始化数据 2. 发送异步请求 3. 执行不需要 DOM 的初始化逻辑 | 不要在此操作 DOM                           |
| **挂载阶段**   | beforeMount   | 挂载开始前，render 函数首次被调用，但 DOM 还未渲染           | 模板已编译完成，但还未挂载到页面上        | 很少使用                                                     | -                                          |
|                | mounted       | 实例已挂载到 DOM 上，DOM 已经渲染完成                        | 可以操作 DOM、访问 $refs                  | 1. 操作 DOM 元素 2. 初始化需要 DOM 的第三方库 3. 添加全局事件监听 4. 发起依赖 DOM 的请求 | 需要 DOM 操作的代码放在这里                |
| **更新阶段**   | beforeUpdate  | 数据发生变化，虚拟 DOM 重新渲染之前                          | 可以获取更新前的 DOM 状态                 | 记录更新前的状态（如滚动位置）                               | -                                          |
|                | updated       | 虚拟 DOM 重新渲染和打补丁之后                                | 组件 DOM 已经更新                         | 操作更新后的 DOM                                             | **避免在此修改数据**，可能导致无限循环更新 |
| **销毁阶段**   | beforeDestroy | 实例销毁之前                                                 | 实例仍然完全可用                          | 1. 清除定时器 2. 移除事件监听 3. 取消网络请求 4. 销毁第三方库实例 | 内存清理的关键阶段                         |
|                | destroyed     | 实例销毁后                                                   | 所有子组件也都被销毁，组件已从 DOM 中移除 | 收尾工作（一般较少使用）                                     | 此时无法访问组件实例                       |
| **激活时触发** | activated     | 路由组件被激活时触发                                         |                                           |                                                              |                                            |
| **失活时触发** | deactivated   | 路由组件失活时触发                                           |                                           |                                                              |                                            |

```
创建实例 → beforeCreate → created → beforeMount → mounted
     ↑                                   ↓
     |                            数据变化触发
     |                                   ↓
销毁实例 ← destroyed ← beforeDestroy ← updated ← beforeUpdate
```



**可以这样快速记**：

1. **数据初始化**：created
2. **DOM 操作**：mounted
3. **状态记录**：beforeUpdate
4. **依赖清理**：beforeDestroy（一般不会在beforeDestroy操作数据，因为即便操作数据，也不会再触发更新流程了）
5. 异步请求：
   - 无 DOM 依赖：created
   - 有 DOM 依赖：mounted

> 💡 记住：**created 用于数据，mounted 用于 DOM**，**beforeDestroy 用于清理**。这是最常用的三个生命周期钩子。



**关键注意事项**

1. **避免内存泄漏**：在 `beforeDestroy` 中务必清理定时器、事件监听和取消未完成的请求

2. 异步请求位置：

   * 不依赖 DOM：`created` 阶段

   - 依赖 DOM：`mounted` 阶段

3. **DOM 操作**：仅在 `mounted`、`beforeUpdate`、`updated` 中进行，优先使用 Vue 数据驱动方式

4. **避免循环更新**：不要在 `updated` 钩子中修改会触发更新的数据

5. **使用 nextT**ick：当需要在\*D**OM\*更新后执行操作时，使用this.nextTick(() => { /* 操作* / })`

6. **this 指向**：不要使用箭头函数定义生命周期钩子，会导致 this 指向错误





## 组件化编程

1. 组件的定义：实现应用中**局部功能代码**和**资源**的**集合**

<img src="./img_vue/image-20251128083017255.png" alt="image-20251128083017255" style="zoom:67%;" />



<img src="./img_vue/image-20251128083133907.png" alt="image-20251128083133907" style="zoom:67%;" />

### 非单文件组件

是什么：一个文件（a.html）中包含有**n个**组件

#### 基本使用

1. **如何定义组件？**

使用 `Vue.extend(options)` 创建，其中 options 和 `new Vue(options)` 时传入的那个 options 几乎一样，但也有点区别：

区别如下：

(1)`el` 不要写，为什么？——最终所有的组件都要经过一个 vm 的管理，由 vm 中的 el 决定服务哪个容器。

(2)`data` 必须写成函数，为什么？——避免组件被复用时，数据存在引用关系。

备注：使用 `template` 可以配置组件结构。

2. **如何注册组件？ ** `components`

局部注册：靠 `new Vue` 的时候传入 `components` 选项

全局注册：靠 `Vue.component('组件名', 组件)`

3. **编写组件标签：**

`<school></school>`

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <hello></hello>
        <h1>{{msg}}</h1>
        <hr>
        <!-- 第三步：编写组件标签 -->
        <school></school>
        <hr>
        <!-- 第三步：编写组件标签 -->
        <student></student>
        <student></student>
    </div>

    <div class="root2">
        <hello></hello>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        // 第一步：创建一个school组件
        const school = Vue.extend({
            template: `
                <div>
                    <h1>学校名称,{{schoolName}}</h1>
                    <h1>学校地址,{{address}}</h1>
                    <button @click="showName">点我提示学校名</button>
                </div>
            `,
            // el: '.root',     // 一定不要写el配置项，因为最终所有的组件都要被一个vm管理，由vm决定服务于哪个容器
            data() {
                return {
                    schoolName: '尚硅谷',
                    address: '北京昌平',
                }
            },
            methods: {  // 需要添加这个配置项
                showName() {
                    alert(this.schoolName);
                }
            }
        })

        // 第一步：创建student组件
        const student = Vue.extend({
            template: `
                <div>
                    <h1>学生名称,{{studentName}}</h1>
                    <h1>学生年龄,{{age}}</h1>    
                </div>
            `,
            data() {
                return {
                    studentName: '王松月',
                    age: 19
                }
            }
        })

        // 第一步创建hello组件 
        const hello = Vue.extend({
            template: `
                <div>
                    <h2>你好啊！</h2>
                </div>
            `,
            data() {
                return {
                    name: '王佳敏'
                }
            }
        })

        // 全局注册组件
        Vue.component('hello', hello)

        // 创建vm
        new Vue({
            el: '.root',
            data: {
                msg: '你好啊'
            },
            // 第二步：注册组件（局部注册）
            components: {
                school: school,   // 可以简写
                student: student  // 可以简写
            }
        })

        new Vue({
            el: '.root2',
        })
    </script>
</body>

</html>
```



#### 注意事项

**关于组件名：**

- 一个单词组成：
  - 第一种写法（首字母小写）：`school`
  - 第二种写法（首字母大写）：`School`
- 多个单词组成：
  - 第一种写法（kebab-case 命名）：`my-school`
  - 第二种写法（CamelCase 命名）：`MySchool`（需要 Vue 脚手架支持）

备注：
 (1) 组件名尽可能回避 HTML 中已有的元素名称，例如：`h2`、`H2` 都不行。
 (2) 可以使用 `name` 配置项指定组件在开发工具中呈现的名字。



**关于组件标签：**

- 第一种写法：`<school></school>`
- 第二种写法：`<school/>`
  备注：不用使用脚手架时，`<school/>` 会导致后续组件不能渲染。

**一个简写方式：**
 `const school = Vue.extend(options)` 可简写为：`const school = options`



#### 组件的嵌套

1. **基本概念**

​	**非单文件组件**：不使用`.vue`文件，直接在JavaScript中定义的组件

​	**适用场景**：小型项目、快速原型开发、简单页面

​	**核心特点**：通过JavaScript对象定义，模板使用字符串形式

2. **组件注册方式**

​	**全局注册**：`Vue.component('component-name', { /* 配置 */ })`

​	**局部注册**：

```js
const ChildComponent = { /* 配置 */ };
const ParentComponent = {
  components: {
    'child-component': ChildComponent
  }
};
```



源代码

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2.组件的嵌套</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <!-- <app></app> -->
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        // 定义一个student组件
        const student = Vue.extend({
            template: `
                <div>
                    <h1>学生名称,{{Name}}</h1>
                    <h1>学生年龄,{{age}}</h1>
                </div>
            `,
            // el: '.root',     // 一定不要写el配置项，因为最终所有的组件都要被一个vm管理，由vm决定服务于哪个容器
            data() {
                return {
                    Name: '王佳敏',
                    age: '19',
                }
            },
        })

        // 定义school组件
        const school = Vue.extend({
            template: `
                <div>
                    <h1>学校名称,{{schoolName}}</h1>
                    <h1>学校地址,{{address}}</h1>
                    <student></student>
                </div>
            `,
            // el: '.root',     // 一定不要写el配置项，因为最终所有的组件都要被一个vm管理，由vm决定服务于哪个容器
            data() {
                return {
                    schoolName: '尚硅谷',
                    address: '北京昌平',
                }
            },
            // 注册组件（局部）
            components: { student }
        })

        // 定义一个hello组件
        const hello = Vue.extend({
            template: `<h1>{{msg}}</h1>`,
            data() {
                return {
                    msg: '欢迎来到尚硅谷学习！'
                }
            }
        })

        // 定义App组件
        const app = Vue.extend({
            template: `
                <div>
                    <school></school>
                    <hr>
                    <hello></hello>
                </div>
            `,
            components: {
                school,
                hello
            }
        })


        // 创建vm
        new Vue({
            template:'<app></app>',
            el: '.root',
            // 注册组件（局部注册）
            components: {app}
        })

    </script>
</body>

</html>
```



#### VueComponent

1. `school`组件本质是一个名为`VueComponent`的构造函数，且不是程序员定义的，是`Vue.extend`生成的。
2. 我们只需要写`<school/>`或`<school></school>`，`Vue`解析时会帮我们创建`school`组件的实例对象，即`Vue`帮我们执行的：`new VueComponent(options)`。
3. 特别注意：每次调用`Vue.extend`，返回的都是一个全新的`VueComponent`！！！
4. 关于`this`指向：
   （1）组件配置中：
   `data`函数、`methods`中的函数、`watch`中的函数、`computed`中的函数，它们的`this`均是【`VueComponent`实例对象】。
   （2）`new Vue`()配置中：
   `data`函数、`methods`中的函数、`watch`中的函数、`computed`中的函数，它们的`this`均是【Vue实例对象】。
5. `VueComponent`的实例对象，以后简称`vc`（也可称之为：组件实例对象）。
   `Vue`的实例对象，以后简称`vm`。

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>vue</title>
    <script type="text/javascript" src="../JS/vue.js"></script>
</head>

<body>
    <div class="root">
        <school></school>
        <hello></hello>
    </div>

    <script type="text/javascript">
        Vue.config.productionTip = false

        // 定义school组件
        const school = Vue.extend({
            name:'school',
            template: `
                <div>
                    <h1>学校名称,{{schoolName}}</h1>
                    <h1>学校地址,{{address}}</h1>
                </div>
            `,
            // el: '.root',     // 一定不要写el配置项，因为最终所有的组件都要被一个vm管理，由vm决定服务于哪个容器
            data() {
                return {
                    schoolName: '尚硅谷',
                    address: '北京昌平',
                }
            },
        })

        // 创建hello组件
        const hello = Vue.extend({
            template:`
                <h2>{{msg}}</h2>
            `,
            data(){
                return {
                    msg:'你好啊'
                }
            }
        })

        console.log('@',school)
        console.log('#',hello)


        // 创建一个vm
        new Vue({
            el:'.root',
            components:{school,hello}
        })

    </script>
</body>

</html>
```



#### 一个重要的内置关系

1. 一个重要的内置关系：`VueComponent.prototype.__proto__ === Vue.prototype`
2. 为什么要有这个关系：让组件实例对象（vc）可以访问到Vue原型上的属性、方法



#### 关于VueComponent

1. school组件本质是一个名为`VueComponent`的构造函数，且不是程序员定义的，是`Vue.extend`生成的。

2. 我们只需要写或，Vue解析时会帮我们创建school组件的实例对象，即Vue帮我们执行的：`new VueComponent(options)`。

3. 特别注意：每次调用`Vue.extend`，返回的都是一个全新的`VueComponent`！！！

4. 关于this指向：

    (1). 组件配置中： data函数、methods中的函数、watch中的函数、computed中的函数 它们的this均是【`VueComponent`实例对象】。

    (2).` new Vue(options)`配置中： data函数、methods中的函数、watch中的函数、computed中的函数 它们的this均是【Vue实例对象】。

5. `VueComponent`的实例对象，以后简称vc（也可称之为：组件实例对象）。 Vue的实例对象，以后简称vm。





### 单文件组件

是什么：一个文件（a.vue）中只包含**一个**组件

（一般开发用这个）

注意：需要脚手架才可以运行





## Vue脚手架

###  创建脚手架的步骤

1. 安装 Vue CLI

```bash
# 使用官方源（避免证书过期问题） 
npm config set registry https://registry.npmjs.org
# 全局安装 Vue CLI
npm install -g @vue/cli
```

2. 检查 Vue CLI 版本

```bash
vue --version
# 需要 4.x 版本才能方便地创建 Vue 2 项目
```

3. 项目初始化

```bash
# 创建新项目
vue create xxx
# 进入项目目录
cd xxx

# 安装依赖 (如果创建过程中未自动安装)
npm install
```

4. 启动开发服务器

```bash
npm run serve
```

### 项目结构概览

```bash
my-vue2-project/
├── node_modules/      # 项目依赖包
├── public/            # 静态资源
├── src/               # 源代码目录
│   ├── assets/        # 静态资源
│   ├── components/    # 组件
│   ├── App.vue        # 根组件
│   └── main.js        # 入口文件
├── .gitignore         # Git 忽略文件
├── babel.config.js    # Babel 配置
├── package.json       # 项目配置和依赖
└── README.md          # 项目说明
```



### 关于不同版本的Vue
1. `vue.js`与`vue.runtime.xxx.j`s的区别：
 （1）`vue.js`是完整版的`Vue`，包含：核心功能+模板解析器。
    （2）`vue.runtime.xxx.j`s是运行版的`Vue`，只包含：核心功能；没有模板解析器。

2. 因为`vue.runtime.xxx.js`没有模板解析器，所以不能使用`template`配置项，需要使用`render`函数接收到的`createElement`函数去指定具体内容。



### Vue.config.js配置文件

> 使用`vue inspect` > `output.js`可以查看`Vue`脚手架的默认配置
> 使用`vue.config.js` 可以对脚手架进行个性化定制，详情见：https://cli.vuejs.org/zh



### ref属性

1. 被用来给元素或子组件注册引用信息（id的替代者）

2. 应用在html标签上获取的是真实DOM元素，应用在组件标签上是组件实例对象（vc）

3. 使用方式： 

   打标识：`<h1 ref="xxx">.....</h1>` 或 `<School ref="xxx"></School>` 

   获取：`this.$refs.xxx`

```vue
<template>
    <div>
        <h1 v-text="msg" ref="title"></h1>
        <button ref="btn" @click="showDom">点我输出上方的dom元素</button>
        <MySchool ref="sch"/>
    </div>
</template>

<script>
import MySchool from './components/school.vue'
export default {
    name: 'App',
    components: { MySchool },
    data() {
        return {
            msg: '欢迎来到云章论坛'
        }
    },
    methods: {
        showDom() {
            console.log(this.$refs.title)   // 真实DOM元素
            console.log(this.$refs.btn)     // 真实DOM元素
            console.log(this.$refs.sch)     // School组件的实例对象（vc）
        }
    }
}
</script>

<style></style>
```





### 配置项 props

功能：让组件接收外部传过来的数据

1. 传递数据：

   ` <Demo name='xxx'/>`

2. 接收数据:

​    (1)第一种方式（只接受）

​    `  props:['name']`

​    (2)第二种方式（限制类型）

```js
props:{
    name:String,
    age:Number
}
```

​    (3)第三种方式（限制类型、限制必要性、指定默认值)

```js
props:{
    name:{
        type:String,
        required:true,
    },
    age:{
        type:Number,
        default:99 // 默认值
    },
    sex:{
        type:String,
        required:true
    }
}
```

  备注：props是只读的，Vue底层会检测你对props的修改，如果进行了修改，就会发出警告，若业务需求确实需要修改，那么请复制props的内容到data中一份，然后去修改data中的数据

```vue
<template>
    <div class="student">
        <h1>{{ msg }}</h1>
        <h2>学生姓名：{{ name }}</h2>
        <h2>学生年龄：{{ age }}</h2>
        <h2>学生性别：{{ myAge+1 }}</h2>
        <button @click="updateAge">尝试修改收到的年龄</button>
    </div>
</template>

<script>
export default {
    name: "MyStudent",
    data() {
        console.log(this)
        return {
            msg: '我是一个做云章论坛的学生',
            myAge:this.age
        }
    },
    methods:{
        updateAge(){
            this.myAge++
        }
    },
    // 简单声明接收
    props:['name','age','sex'], 

    // 接收的同时对数据进行类型限制+默认值的指定+必要性的限制
    // props:{
    //     name:{
    //         type:String,
    //         required:true,
    //     },
    //     age:{
    //         type:Number,
    //         default:99 // 默认值
    //     },
    //     sex:{
    //         type:String,
    //         required:true
    //     }
    // }
}
</script>

<style>
    .school{
        background-color: #70a6be;
    }
</style>
```





### mixin（混入）

 功能：可以把多个组件共用的配置提取成一个混入对象

 使用方式：

​    第一步定义混合，例如：

```js
{
    data(){...},
    methods:{...}
    ...
}
```

​    第二步使用混入，例如：

​      1. 全局混入：`Vue.mixin(xxx)`

​      2. 局部混入：`mixins：['xxx']`

```vue
student.vue 文件

<template>
    <div class="student">
        <h2 @click="showName">学生姓名：{{ name }}</h2>
        <h2>学生性别：{{ sex }}</h2>
    </div>
</template>

<script>
// import { mixin,mixin2 } from '../mixin'
export default {
    name: "MyStudent",
    data() {
        console.log(this)
        return {
            name: 'WANGJIAMIN',
            sex: '女'
        }
    },
    // mixin:[mixin,mixin2]
}
</script>

<style>
.school {
    background-color: #70a6be;
}
</style>
```

```js
main.js文件

import Vue from 'vue'
import App from './App.vue'
import { mixin,mixin2 } from './mixin'
Vue.config.productionTip = false
// 在main.js中引入 其他地方就不用引入了
Vue.mixin(mixin)
Vue.mixin(mixin2)

// 创建vm
new Vue({
    el:'#app',
    render:h =>h(App)
})
```



 

### 插件

功能：用于增强`Vue`

本质：包含`install`方法的一个对象，`install`的第一个参数是`Vue`，第二个以后是插件使用者传递的数据

定义插件：

```js
    对象.install = function(Vue,options){
        // 1. 添加全局过滤器
        Vue.filter(...)

        // 2. 添加全局指令
        Vue.derective(...)

        // 3. 配置全局混入（合）
        Vue.mixin(...)

        // 4. 添加实例方法
        Vue.prototype.$myMethods = function(){...}
        Vue.prototype.$myProperty = xxx
    }

```

使用插件：`Vue.use()`



### scoped样式

作用：让样式在局部生效，防止冲突

写法：`<style scoped>`

```vue
<template>
    <div class="demo">
        <h2 class="title ">学生姓名：{{ name }}</h2>
        <h2>学生性别：{{ sex }}</h2>
    </div>
</template>

<script>
export default {
    name: "MyStudent",
    data() {
        return {
            name: 'WANGJIAMIN',
            sex: '女'
        }
    },
}
</script>

<style scoped>
    .demo{
        background-color: #909090;
    }
</style>
```





## Todo-list案例

1. 组件化编码流程
   （1）差分静态组件：组件要按照功能点拆分，命名不要与html元素冲突
   （2）实现动态组件：考虑好数据的存放位置，数据是一个组件再用，还是一些组件在用：
       1）.一个组件再用：放在组件自身即可。
       2）.一些组件再用：放在他们共同的父组件上（状态提升）
   （3）实现交互：从绑定事件开始
2. props适用于：
   （1）父组件===>子组件 通信
   （2）子组件===>父组件 通信（要求父先给子一个函数）
3. 使用v-model时要切记：v-model绑定的值不能是props传过来的值，因为props是不可以修改的
4. props传过来的若是对象类型的值，修改对象中的属性时Vue不会报错，但是不推荐这么做





## webStorage

1. 存储内容大小一般支持5MB左右（不同浏览器可能还不一样）

1. 浏览器端通过 `Window.sessionStorage` 和 `Window.localStorage` 属性来实现本地存储机制。

2. 相关API：
   (1)`xxxxxStorage.setItem('key', 'value');`
   	该方法接受一个键和值作为参数，会把键值对添加到存储中，如果键名存在，则更新其对应的值。

   (2)`xxxxxStorage.getItem('person');`

   ​    该方法接受一个键名作为参数，返回键名对应的值。

   (3)`xxxxxStorage.removeItem('key');`
       该方法接受一个键名作为参数，并把该键名从存储中删除。

   (4)`xxxxxStorage.clear()`
       该方法会清空存储中的所有数据。

3. 备注：
   `SessionStorage`存储的内容会随着浏览器窗口关闭而消失。

   `LocalStorage`存储的内容，需要手动清除才会消失。

   `xxxxxStorage.getItem(xxx) `如果`xxx`对应的value获取不到，那么`getItem`的返回值是`null`。

   `JSON.parse(null)` 的结果依然是`null`。



案例：本地存储--`LocalStorage`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LocalStorage</title>
</head>
<body>
    <h2>LocalStorage</h2>
    <button onclick="saveData()">点我保存一个数据</button>
    <button onclick="readData()">点我读取一个数据</button>
    <button onclick="deleteData()">点我删除一个数据</button>
    <button onclick="deleteAllData()">点我清空数据</button>

    <script type="text/javascript">
        let p = {name:'WANGJIAMIN',age:19}
        function saveData(){
            LocalStorage.setItem('msg','hello')
            LocalStorage.setItem('msg2',666)
            LocalStorage.setItem('person',JSON.stringify(p))
        }
        function readData(){
            console.log(LocalStorage.getItem('msg2'))
            console.log(LocalStorage.getItem('msg'))

            const result = LocalStorage.getItem('person')
            console.log(JSON.parse(result))
        }
        function deleteData(){
            LocalStorage.removeItem('msg')
            LocalStorage.removeItem('msg2')
        }
        function deleteAllData(){
            LocalStorage.clear()
        }
    </script>
</body>
</html>
```

案例：会话存储--`sessionStorage`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sessionStorage</title>
</head>
<body>
    <h2>sessionStorage</h2>
    <button onclick="saveData()">点我保存一个数据</button>
    <button onclick="readData()">点我读取一个数据</button>
    <button onclick="deleteData()">点我删除一个数据</button>
    <button onclick="deleteAllData()">点我清空数据</button>

    <script type="text/javascript">
        let p = {name:'WANGJIAMIN',age:19}
        function saveData(){
            sessionStorage.setItem('msg','hello')
            sessionStorage.setItem('msg2',666)
            sessionStorage.setItem('person',JSON.stringify(p))
        }
        function readData(){
            console.log(sessionStorage.getItem('msg2'))
            console.log(sessionStorage.getItem('msg'))

            const result = sessionStorage.getItem('person')
            console.log(JSON.parse(result))
        }
        function deleteData(){
            sessionStorage.removeItem('msg')
            sessionStorage.removeItem('msg2')
        }
        function deleteAllData(){
            sessionStorage.clear()
        }
    </script>
</body>
</html>
```





## 组件的自定义事件

1. 一种组件通信的方式，适用于：**子组件==>父组件**

2. 使用场景：A是父组件，B是子组件，B想给A传数据，那么就要在A中给B绑定自定义事件（事件的回调在A中）

3. 绑定自定义事件：

   （1）第一种方式，在组件中：`<Demo @atguigu='test'/>`或`<Demo v-on:atguigu='test'/>`

   （2）第二种方式，在父组件中：

   ```js
   <Demo ref="demo"/>
   ...
   mounted(){
       this.$refs.xxx.$on('atguigu',this.test)
   }
   ```

   （3）若想让自定义事件只能触发一次，可以使用`once`修饰符，或`$once`方法

4. 触发自定义事件：`this.$emit('atguigu',数据)`

5. 解绑自定义数据`this.$off('atguigu')`

6. 组件上也可以绑定原生DOM事件，需要使用`native`修饰符

7. 注意：通过`this.$ref.xxx.$on('atguigu',回调)`绑定自定义事件时，回调要么配置在`methods`中，要么用箭头函数，否则this指向会出问题





## 全局事件总线

1. 一种组件间通信的方式，适用于**任意组件间通信**
2. Vue 实例本身就具有事件系统，包含以下方法：
   - `$on(eventName, callback)`: 监听事件
   - `$emit(eventName, data)`: 触发事件
   - `$off(eventName)`: 移除事件监听
3. 安装全局事件总线：

```js
new Vue({
	...
    beforeCreate(){
    	Vue.prototype.$bus = this // 安装全局事件总线，$bus就是当时应用的vm
	},
    ...
})
```

4. 使用事件总线：

（1）接收数据：A组件想接收数据，则在A组件中给$bus绑定自定义事件，事件的回调留在A组件自身

```js
methods(){
    demo(data){...}
}
...
mounted(){
    this.$bus.$on('xxx',this.demo)
}
```

（2）提供数据：`this.$bus.$emit('xxx',数据)`

5. 最好在`beforeDestroy`钩子中，用$off去解绑当前组件所有用到的事件

6. 因为你在 `beforeDestroy` 中设置 `Vue.prototype.$bus = this`，这会导致：
   - `beforeDestroy` 只在组件销毁时才运行，而你的组件还没加载完。
   - 当 `List.vue` 的 `mounted` 钩子运行时，`$bus` 尚未被赋值，所以是 `undefined`。
   - 然后 `this.$bus.$on(...)` 就报错了：`Cannot read properties of undefined (reading '$on')`

​		解决方案：

```js
import Vue from 'vue'
import App from './App.vue'

Vue.config.productionTip = false
Vue.prototype.$bus = new Vue()

new Vue({
  render: h => h(App),
}).$mount('#app')
```



## 消息订阅与发布 pubsub

1. 一种组件间通信的方式，适用于**任意组件间通信**

2. 使用步骤：

   （1）安装pubsub：`npm i pubsub-js`

   （2）引入：`import pubsub from 'pubsub-js'`

   （3）加收数据：A组件想接收数据，则在A组件中订阅消息，订阅的**回调留在A组件自身**

   ```js
   methods(){
       demo(data){...}
   }
   ...
   mounted(){
       this.pid = pubsub.subscribe('xxx',this.demo)  // 订阅消息
   }
   ```

3. 提供数据：`pubsub.publish('xxx',数据)`

4. 最好在beforeDestroy钩子中，用`PubSub.unsubscribe(pid)`去**取消订阅**



 

## nextTick

1. 语法：`this.$nextTick(回调函数)`
2. 作用：在下一次DOM更新结束后执行其指定的回调
3. 什么时候用：当改变数据后，要基于更新后的新DOM进行某些操作时，要在nextTick所指定的回调函数中执行





## 过渡与动画

1. 作用：在插入、更新或移除DOM元素时，再合适的时候给元素添加样式类名
2. 图示：

![image-20251208102631625](./img_vue/image-20251208102631625.png)

3. 写法：

   （1）准备好样式：

   * 元素进入的样式：
     1. `v-enter`：进入的起点
     2. `v-enter-active`：进入过程中
     3. `v-enter-to`：进入的终点
   * 元素离开的样式：
     1. `v-leave`：离开的起点
     2. `v-leave-active`：离开过程中
     3. `v-leave-to`：离开的终点

   （2）使用`<transition>`包裹要过渡的元素，并配置name属性:

   ```vue
   <transition name='hello' appear>
       <h1 v-show="isShow">你好</h1>
   </transition>
   ```

   （3）备注：若有多个元素需要过度，则需要使用：`<trasition-group>`，且每个元素都要指定`key`值

4. 第三方库

   （1）在npm中搜索`animate.css`这个过渡和动画的第三方库

   （2）安装第三方库

   ```css
   npm install animate.css
   ```

   （3）引入

   ```css
   import 'animate.css';
   ```

   （4）使用

   ```vue
   <h1 class="animate__animated animate__bounce">An animated element</h1>
   ```

   或者

   ```vue
   <transition-group 
       name="animate__animated animate__bounce" 
       enter-active-class="animate__swing" 
       leave-active-class="animate__backOutUp" 
       appear
   >
   </transition-group>
   
   ```

> 案例：

（1）动画

```html
<template>
    <div>
        <button @click="isShow = !isShow">显示/隐藏</button>
        <transition appear>
            <h1 v-show="isShow">你好</h1>
        </transition>
    </div>
</template>

<script>
export default {
    name: 'FiFirst',
    data() {
        return {
            isShow: true
        }
    }
}
</script>

<style scoped>
h1 {
    background-color: #5c5cbe;
}

/* 进入动画 */
.v-enter-active {
    animation: atguigu 1s;
}

/* 离开动画 */
.v-leave-active {
    animation: atguigu 1s reverse;
}

@keyframes atguigu {
    from {
        transform: translateX(-100%);
    }

    to {
        transform: translateX(0px);
    }
}
</style>
```

（2）过渡

```html
<template>
    <div>
        <button @click="isShow = !isShow">显示/隐藏</button>
        <transition-group name="hello" appear>
            <h1 v-show="isShow" key="1">你好</h1>
            <h2 v-show="isShow" key="2">cloudScript</h2>
        </transition-group>
    </div> 
</template>

<script>
export default {
    name: 'FiFirst',
    data() {
        return {
            isShow: true
        }
    }
}
</script>

<style scoped>
h1 {
    background-color: #c496e9;
}

h2 {
    background-color: #989dcf;
}

/* 进入的起点 , 离开的终点*/
.hello-enter,
.hello-leave-to {
    transform: translateX(-100%);
}

.hello-enter-active,
.hello-leave-active {
    transition: 0.5s linear;
}

/* 进入的终点 ,离开的起点*/
.hello-enter-to,
.hello-leave {
    transform: translateX(0);
}
</style>
```

（3）第三方库

```html
<template>
    <div>
        <button @click="isShow = !isShow">显示/隐藏</button>
        <transition-group 
            name="animate__animated animate__bounce" 
            enter-active-class="animate__swing" 
            leave-active-class="animate__backOutUp" 
            appear
        >
            <h1 v-show="isShow" key="1">你好</h1>
            <h2 v-show="isShow" key="2">cloudScript</h2>
        </transition-group>
    </div> 
</template>

<script>
import 'animate.css'
export default {
    name: 'FiFirst',
    data() {
        return {
            isShow: true
        }
    }
}
</script>

<style scoped>
h1 {
    background-color: #c496e9;
}

h2 {
    background-color: #989dcf;
}

</style>
```





## Vue脚手架配置代理

**方法一**

在`vue.config.js`中添加如下配置：

```js
devServer:{
	proxy:'http://localhost:5000'
}
```

说明：

1. 优点：配置简单，请求资源时直接发给前端（8080）即可
2. 缺点：不能配置多个代理，不能灵活地控制请求是否走代理。
3. 工作方式：若按照上述配置代理，当请求了前端不存在的资源时，那么该请求会转发给服务器（优先匹配前端资源）。

**方法二**

在`vue.config.js`中添加如下配置： 

```js
module.exports = {
  devServer: {
    proxy: {
      '/api1': {
        target: 'http://localhost:5000',
        changeOrigin: true,
        pathRewrite: {'^/api1': ''}
      },
      '/api2': {
        target: 'http://localhost:5001',
        changeOrigin: true,
        pathRewrite: {'^/api2': ''}
      }
    }
  }
}
```

说明：

1. 优点：可以配置多个代理，且可以灵活的控制请求是否走代理
2. 缺点：配置略微繁琐，请求资源时必须加前缀

> 案例

（1）App.vue

```vue
<template>
    <div>
        <button @click="getStudents">获取信息</button>
    </div>
</template>

<script>
import axios from 'axios'
export default { 
    name: 'App',
    methods: {
        getStudents() {
            axios.get('http://123.57.83.80:7071/students').then(
                response =>{
                    console.log('请求成功了',response.data)
                },
                error =>{
                    console.log('请求失败了',error.message)
                }
            )
        }
    }
}
</script>

<style></style>
```

（2）vue.config.js

```js
module.exports = {
  devServer: {
    proxy: {
      '/api': {  // 匹配所有以'/api'开头的请求路径
        target: 'http://123.57.83.80:7071',  // 代理目标的基础路径
        changeOrigin: true,
        pathRewrite: {
          '^/api': '/students', // 将 /api 请求映射到 /article
          ws:true, // 用于支持websocket
          changeOrigin:false  // 用于控制请求头中的host值
        }
      }
    }
  }
}
```





## slot 插槽

1. 作用：让父组件可以向子组件指定位置插入html结构，也是一种组件间通信的方式，适用于`父组件===>子组件`

2. 分类：默认插槽、具名插槽、作用域插槽

3. 使用方式：

   （1）默认插槽：

   `Category.vue`

   ```html
   <template>
     <div id="Category">
       <h3>{{title}}分类</h3>
       <!-- 定义一个插槽（挖个坑，等组件的使用者进行填充） -->
       <slot></slot>
     </div>
   </template>
   
   <script>
   export default {
   name:'CaCategory',
   props:['listData','title']
   }
   </script>
   
   <style>
   #Category{
       background-color: #b7b7df;
       width: 200px;
   }
   h3{
     text-align: center;
     background-color: #b598cf;
   }
   </style>
   ```

   `App.vue`

   ```html
   <template>
     <div id="container">
       <Category title="美食">
         <img src="./assets/冲刺.png" alt="" style="width: 200px;">
       </Category>
       <Category title="游戏">
         <ul>
           <li v-for="(item, index) in games" :key="index">{{ item }}</li>
         </ul>
       </Category>
       <Category title="书籍">
         <img src="./assets/猫爪爪.gif" alt="" style="width: 200px;">
       </Category>
     </div>
   </template>
   
   <script>
   import Category from './components/Category.vue'
   export default {
     name: 'App',
     components: { Category },
     data() {
       return {
         foods: ['火锅', '烤串', '螺蛳粉', '牛骨头'],
         games: ['我的世界', '星露谷'],
         books: ['《解忧杂货铺》', '《飘》']
       }
     }
   }
   </script>
   
   <style>
   #container {
     display: flex;
     justify-content: space-around;
   }
   </style>
   ```

   （2）具名插槽

   `Category.vue`

   ```html
   <template>
     <div id="Category">
       <h3>{{title}}分类</h3>
       <!-- 定义一个插槽（挖个坑，等组件的使用者进行填充） -->
       <slot name="center"></slot>
       <slot name="footer"></slot>
     </div>
   </template>
   
   <script>
   export default {
   name:'CaCategory',
   props:['listData','title']
   }
   </script>
   
   <style>
   #Category{
       background-color: #b7b7df;
       width: 200px;
   }
   h3{
     text-align: center;
     background-color: #b598cf;
   }
   </style>
   ```

   `App.vue`

   ```html
   <template>
     <div id="container">
       <Category title="美食">
         <img slot="center" src="./assets/冲刺.png" alt="" style="width: 200px;">
         <a slot="footer" href="https://www.cloudscript.club/">cloudscript</a>
       </Category>
       <Category title="游戏">
         <ul slot="center">
           <li v-for="(item, index) in games" :key="index">{{ item }}</li>
         </ul>
         <div class="foot" slot="footer">
           <a href="https://www.cloudscript.club/">单机游戏</a>
           <a href="https://www.cloudscript.club/">网络游戏</a>
         </div>
       </Category>
       <Category title="书籍">
         <img slot="center" src="./assets/猫爪爪.gif" alt="" style="width: 200px;">
         <template>
           <div slot="footer">
             <a href="https://www.cloudscript.club/">今典</a>
             <a href="https://www.cloudscript.club/">热门</a>
             <a href="https://www.cloudscript.club/">推荐</a>
           </div>
           <h4 slot="footer">欢迎前来观影</h4>
         </template>
       </Category>
     </div>
   </template>
   
   <script>
   import Category from './components/Category.vue'
   export default {
     name: 'App',
     components: { Category },
     data() {
       return {
         foods: ['火锅', '烤串', '螺蛳粉', '牛骨头'],
         games: ['我的世界', '星露谷'],
         books: ['《解忧杂货铺》', '《飘》']
       }
     }
   }
   </script>
   
   <style>
   #container,
   .foot {
     display: flex;
     justify-content: space-around;
   }
   
   h4 {
     text-align: center;
   }
   </style>
   ```

   （3）作用域插槽

   1. 理解：**数据在组件的自身，但根据数据生成的结构需要组建的使用者来决定。**（games数据在Category组件中，但使用数据所遍历出来的结构由App组件决定）




## Vuex

### Vuex是什么

1. 概念：专门在Vue中实现集中式状态（数据）管理的一个Vue插件，对vue应用中多个组建的共享状态进行集中式的管理（读/写），也是一种组件间通信的方式，且用于任意组件间通信

2. 什么时候使用vuex？

   多个组件需要共享数据时

<img src="./img_vue/image-20251210103255977.png" alt="image-20251210103255977" style="zoom:67%;" />

###  Vuex的工作原理图

<img src="./img_vue/image-20251210142539063.png" alt="image-20251210142539063" style="zoom:80%;" />

`State`：是一个对象 

`Vue Components`：组件

`Dispatch`：是个函数，`dispatch('动作类型',值)`

`Actions`：**方法集合**，（对象字面量，值是函数），有一个对象名和`Dispatch`中的都动作类型一致，会引起`Actions`对象的函数的调用，这个函数一旦被调用，就收到了传递过来的值。`Actions` **不能直接修改 state**，必须通过 `commit` 调用 mutation

`Commit`：`commit` 是一个方法，由 `Actions` 调用来触发`Mutations`,它的作用是通知 Vuex：“请执行某个 mutation”。

`Mutations`：**方法集合**，（对象字面量，值是函数）。`Mutations` 是**唯一能修改 state 的地方**，每个 mutation 函数接收两个参数：`(state, payload)`，`state`：当前的 state 对象，`payload`：从 `commit` 传来的数据

`Render`：渲染

绿色虚线区：`vuex`

`store`：`Vuex`的核心确实是`store`实例，store 包含`Actions`，`Mutations`，`State` 这三个容器对象

> 注意：

`Actions`有些时候可以省略，在没有其他的业务的时候；但是有其他业务逻辑的时候就必须要用`Actions`

### 搭建Vuex环境

1. 创建文件`src/store/index.js`

```js
// 该文件用于创建Vuex中最为核心的store
// 引入vue
import Vue from 'vue'
// 引入Vuex
import Vuex from 'vuex'
// 应用Vuex插件
Vue.use(Vuex)
// 准备actions--用于响应组件中的动作
const actions = {}
// 准备mutations--用于操作数据（state）
const mutations = {}
// 准备state--用于存储数据
const state = {}

// 创建并导出store
export default new Vuex.Store({
    actions,
    mutations,
    state,
})
```

2. 在`main.js`中创建vm时传入`store`配置项

```js
import Vue from 'vue'
import App from './App.vue'

// 使用插件
import vueResource from 'vue-resource'

// 引入store
import store from './store/index'

Vue.config.productionTip = false
// Vue.prototype.$bus = new Vue()

// 使用插件
Vue.use(vueResource)

new Vue({
  render: h => h(App),
  store,
  beforeDestroy(){
    Vue.prototype.$bus = this
  }
}).$mount('#app')

```

### 基本使用

1. 初始化数据、配置`actions`、配置`mutations`、操作文件`store.js`

```js
// 该文件用于创建Vuex中最为核心的store
// 引入vue
import Vue from 'vue'
import { nanoid } from 'nanoid'
// 引入Vuex
import Vuex from 'vuex'
// 应用Vuex插件
Vue.use(Vuex)

// 求和相关的功能
const countOptions = {
    namespaced: true,
    actions: {
        jiaOdd(context, value) {
            console.log('actions中的jiaOdd被调用了')
            if (context.state.sum % 2) {
                context.commit('JIA', value)
            }
        },
        jiaWait(context, value) {
            console.log('actions中的jiaOdd被调用了')
            setTimeout(() => {
                context.commit('JIA', value)
            }, 1000)
        },
    },
    mutations: {
        JIA(state, value) {
            console.log('mutations中的JIA', state, value)
            state.sum += value
        },
        JIAN(state, value) {
            console.log('mutations中的JIAN', state, value)
            state.sum -= value
        }
    },
    state: {
        sum: 0,  // 当前的和
        school: '尚硅谷',
        subject: '前端',
    },
    getters: {
        bigSum(state) {
            return state.sum * 10
        }
    },

}
// 人员管理相关的功能
const personOptions = {
    namespaced: true,
    actions: {
        addWang(context, value) {
            console.log(value);

            if (value.indexOf('王') === 0) {
                context.commit('ADD_PERSON', value)
            } else {
                // alert('添加的人必须姓王')
                console.log('不姓王');

            }
        }
    },
    mutations: {
        ADD_PERSON(state, value) {
            console.log(value);
            const personObj = { id: nanoid(), name: value }
            console.log('mutations中的ADD_PERSON被调用了')
            state.personList.unshift(personObj)
        }
    },
    state: {
        personList: [
            { id: '001', name: '张三' }
        ]
    },
    getters: {
        firstPersonName(state) {
            return state.personList[0].name
        }
    },

}


// 创建并导出store
export default new Vuex.Store({
    modules: {
        countAbout: countOptions,
        personAbout: personOptions
    }
})

```

2. 组件中读取vuex中的数据：`$store.state.sum`
3. 组件中修改vuex中的数据：`$store.dispatch('action中的方法名,数据')`或`$store.commit('mutations中的方法名',数据)`

> 备注：若没有网络请求或其他业务逻辑，组件中也可以越过actions，即不写`dispatch`，直接编写`commit`





### getters配置项

1. 概念：当state中的数据需要经过加工后在使用时，可以使用getters加工
2. 在`store.js`中追加`getters`配置

```js
const getters = {
  bigSum(state) {
    return state.sum * 10
  }
}

// 创建并暴露 store
export default new Vuex Store({
  // ... 其他配置
  getters
})
```

3. 组件中读取数据：

```js
$this.store.getters.bigSum
```





### 四个map方法的使用

1. **`mapState`方法**：用于帮助我们映射state中的数据为计算属性

```js
computed: {
  // 借助 mapState 生成计算属性：sum、school、subject（对象写法）
  ...mapState({ sum: 'sum', school: 'school', subject: 'subject' }),

  // 借助 mapState 生成计算属性：sum、school、subject（数组写法）
  ...mapState(['sum', 'school', 'subject'])
}
```

✅ 说明：

- 对象写法：可以自定义计算属性名（如 `sum: 'sum'` 表示组件中用 `sum` 访问 state 中的 `sum`）。
- 数组写法：属性名与 state 中的 key 一致。



2. **`mapGetters` 方法：**用于帮助我们映射 `getters` 中的数据为计算属性。

```js
computed: {
  // 借助 mapGetters 生成计算属性：bigSum（对象写法）
  ...mapGetters({ bigSum: 'bigSum' }),

  // 借助 mapGetters 生成计算属性：bigSum（数组写法）
  ...mapGetters(['bigSum'])
}
```

✅ 说明：

- 类似于 `mapState`，支持对象和数组两种形式。
- 组件中可直接使用 `bigSum` 获取 `getters.bigSum` 的值。



3. **`mapActions` 方法：**用于帮助我们生成与 `actions` 对话的方法，即包含 `$store.dispatch(xxx)` 的函数。

```js
methods: {
  // 靠 mapActions 生成：incrementOdd、incrementWait（对象形式）
  ...mapActions({ incrementOdd: 'jiaOdd', incrementWait: 'jiaWait' }),

  // 靠 mapActions 生成：incrementOdd、incrementWait（数组形式）
  ...mapActions(['jiaOdd', 'jiaWait'])
}
```

✅ 说明：

- 使用后可在组件方法中直接调用 `this.incrementOdd()`，等价于 `this.$store.dispatch('jiaOdd')`。
- 对象写法可自定义方法名，数组写法则保持原 action 名。



4. **`mapMutations` 方法：**用于帮助我们生成与 `mutations` 对话的方法，即：包含 `$store.commit(xxx)` 的函数。

```js
methods: {
  // 靠 mapMutations 生成：increment、decrement（对象形式）
  ...mapMutations({ increment: 'JIA', decrement: 'JIAN' }),

  // 靠 mapMutations 生成：JIA、JIAN（数组形式）
  ...mapMutations(['JIA', 'JIAN'])
}
```

✅ 说明：

- 使用后可在组件中直接调用 `this.increment()` 或 `this.JIA()`，等价于 `this.$store.commit('JIA')`。

- 对象写法可自定义方法名，数组写法则使用 mutation 的原始名称。

- `mapActions` 与 `mapMutations` 使用时，若需要传递参数，需注意：

  > **在模板中绑定事件时传递好参数，否则参数是事件对象。**





## router 路由 

### vue-router 

vue的一个插件库，专门用来实现SPA应用

### SPA应用

1. 单页 Web 应用（single page web application，SPA）。
2. 整个应用只有一个完整的页面。
3. 点击页面中的导航链接不会刷新页面，只会做页面的局部更新。
4. 数据需要通过 ajax 请求获取。

### 路由的简介

1. 路由就是一组key-value的对应关系
2. 多个路由，需要经过路由器的管理

- key1 + value1 => 路由 route
- key2 + value2 => 路由 route
- key3 + value3 => 路由 route
- key4 + value4 => 路由 route



### 路由分类

**1. 后端路由：**

1. 理解：value 是 function，用于处理客户端提交的请求。
2. 工作过程：服务器接收到一个请求时，根据请求路径找到匹配的函数来处理请求，返回响应数据。

**2. 前端路由：**

1. 理解：value 是 component，用于展示页面内容。
2. 工作过程：当浏览器的路径改变时，对应的组件就会显示。



### 基本使用

1. 安装vue-router，命令：

```vue
npm i vue-router
```

2. 应用插件

```
Vue.use(VueRouter)
```

3. 编写router配置项

```js
// 引入 VueRouter
import VueRouter from 'vue-router'

// 引入组件
import About from '../components/About'
import Home from '../components/Home'

// 创建 router 实例对象，去管理一组一组的路由规则
const routes = new VueRouter({
  routes: [
    {
      path: '/about',
      component: About
    },
    {
      path: '/home',
      component: Home
    }
  ]
})

// 暴露 router
export default router
```

4. 实现切换（active-class可配置高亮样式）

```vue
<router-link active-class="active" to="/about">About</router-link>
```

5. 指定展示位置

```vue
<router-view></router-view>
```



### 注意点

1. 路由组件通常存放在 **pages** 文件夹，一般组件通常存放在 **components** 文件夹。
2. 通过切换，“隐藏”了的路由组件，默认是被销毁掉的，需要的时候再去挂载。
3. 每个组件都有自己的 **$route** 属性，里面存储着自己的路由信息。
4. 整个应用只有一个 router，可以通过组件的 **$router** 属性获取到。



### 多级路由

1. 配置路由规则，使用children配置项：

```js
routes: [
  {
    path: '/about',
    component: About,
  },
  {
    path: '/home',
    component: Home,
    children: [ // 通过 children 配置子级路由
      {
        path: 'news', // 此处一定不要写：/news
        component: News
      },
      {
        path: 'message', // 此处一定不要写：/message
        component: Message
      }
    ]
  }
]
```

2. 跳转（要写完整的路径）

```vue
<router-link to="/home/news">News</router-link>
```



### 命名路由

1. 作用：可以简化路由的内容

2. 如何使用？

（1）给路由命名：

```js
{
  path: '/demo',
  component: Demo,
  children: [
    {
      path: 'test',
      component: Test,
      children: [
        {
          name: 'hello', // 给路由命名
          path: 'welcome',
          component: Hello,
        }
      ]
    }
  ]
}
```

（2）简化跳转

```vue
简化前：需要写完整的路径
<router-link to="/demo/test/welcome">跳转</router-link>

简化后：直接通过名字跳转
<router-link 
  :to="{
    name: 'hello',
    query: {
      id: 666,
      title: '你好'
    }
  }"
>跳转</router-link>
```



### 路由的params参数

1. 配置路由，声明接受params参数

```js
{
  path: '/home',
  component: Home,
  children: [
    {
      path: 'news',
      component: News
    },
    {
      component: Message,
      children: [
        {
          name: 'xiangqing',
          path: 'detail/:id/:title', // 使用占位符声明接收params参数
          component: Detail
        }
      ]
    }
  ]
}
```

2. 传递参数

```vue
<!-- 跳转并携带params参数，to的字符串写法 -->
<router-link :to="/home/message/detail/666/你好">跳转</router-link>

<!-- 跳转并携带params参数，to的对象写法 -->
<router-link 
  :to="{
    name: 'xiangqing',
    params: {
      id: 666,
      title: '你好'
    }
  }"
>跳转</router-link>
```

> 路由携带params参数时，若使用to的对象写法，则不能使用path配置项，必须使用name配置

3. 接收参数

```
$router.params.id
$router.params.title
```



### 路由的props配置

作用：让路由组件更方便的接收到参数

```js
{
  name: 'xiangqing',
  path: 'detail/:id',
  component: Detail,

  // 第一种写法：props值为对象，该对象中所有的key-value的组合最终都会通过props传给Detail组件
  // props: {a: 900}

  // 第二种写法：props值为布尔值，布尔值为true，则把路由收到的所有params参数通过props传给Detail组件
  // props: true

  // 第三种写法：props值为函数，该函数返回的对象中每一组key-value都会通过props传给Detail组件
  props(route) {
    return {
      id: route.query.id,
      title: route.query.title
    }
  }
}
```



### `<router-link>` 的 replace 属性

1. 作用：控制路由跳转时操作浏览器历史记录的模式
2. 浏览器的历史记录有两种写入方式：分别为 `push` 和 `replace`，`push`是追加历史记录，`replace` 是替换当前记录。路由跳转时候默认为 `push`
3. 如何开启` replace` 模式：`<router-link replace ......>News</router-link>`



### 编程式路由导航

1. 作用：不借助`<router-link>`的路由导航，让路由跳转更加灵活
2. 具体代码

```js
// $router的两个API
this.$router.push({
  name: 'xiangqing',
  params: {
    id: xxx,
    title: xxx
  }
})

this.$router.replace({
  name: 'xiangqing',
  params: {
    id: xxx,
    title: xxx
  }
})

this.$router.forward() // 前进
this.$router.back()    // 后退
this.$router.go()      // 可前进也可后退
```

  

### 缓存路由组件

1. 作用：让不展示的路由组件保持挂载，不被销毁

2. 具体编码：

```vue
<keep-alive include="News">
    <router-veiw></router-veiw>
</keep-alive>
```



### 路由组件独有的两个钩子

> 可以看`生命周期钩子表格`那一块

1. 作用：路由组件所独有的两个钩子，用于捕获有组建的激活状态
2. 具体名字：

​		（1）`activated`路由组件被激活时触发

​		（2）`deactivated`路由组件失活时触发



### 路由守卫

1. 作用：对路由进行权限控制
2. 分类：全局守卫、独享首位、组件内守卫



#### 全局守卫

前置路由：beforeEach ； 后置路由：afterEach

```js
// 全局前置守卫：初始化时执行、每次路由切换前执行
router.beforeEach((to, from, next) => {
  console.log('beforeEach', to, from)
  if (to.meta.isAuth) { // 判断当前路由是否需要进行权限控制
    if (localStorage.getItem('school') === 'atguigu') { // 权限控制的具体规则
      next() // 放行
    } else {
      alert('暂无权限查看')
      // next({name: 'guanyu'})
    }
  } else {
    next() // 放行
  }
})

// 全局后置守卫：初始化时执行、每次路由切换后执行
router.afterEach((to, from) => {
  console.log('afterEach', to, from)
  if (to.meta.title) {
    document.title = to.meta.title // 修改网页的title
  } else {
    document.title = 'vue_test'
  }
})
```



#### 独享路由守卫  beforeEnter

```js
beforeEnter(to, from, next) {
  console.log('beforeEnter', to, from)
  if (to.meta.isAuth) { // 判断当前路由是否需要进行权限控制
    if (localStorage.getItem('school') === 'atguigu') {
      next()
    } else {
      alert('暂无权限查看')
      // next({name: 'guanyu'})
    }
  } else {
    next()
  }
}
```



#### 组件内守卫

```js
// 进入守卫：通过路由规则，进入该组件时被调用
beforeRouteEnter (to, from, next) {
},

// 离开守卫：通过路由规则，离开该组件时被调用
beforeRouteLeave (to, from, next) {
}
```



### 路由器的两种工作模式

1. 对于一个url来说，什么是hash值？—— #及其后面的内容就是hash值。
2. hash值不会包含在 HTTP 请求中，即：hash值不会带给服务器。
3. hash模式：
   1. 地址中永远带着#号，不美观。
   2. 若以后将地址通过第三方手机app分享，若app校验严格，则地址会被标记为不合法。
   3. 兼容性较好。
4. history模式：
   1. 地址干净，美观。
   2. 兼容性和hash模式相比略差。；/////////////
   3. 应用部署上线时需要后端人员支持，解决刷新页面服务端404的问题。





## UI组件库

### 常用的UI组件库

移动端常用 UI 组件库

1. **Vant** - https://youzan.github.io/vant
2. **Cube UI** - https://didi.github.io/cube-ui
3. **Mint UI** - http://mint-ui.github.io

7.2 PC 端常用 UI 组件库

1. **Element UI** - https://element.eleme.cn
2. **IView UI** - https://www.iviewui.com



### 步骤

```vue
$ npm i --save ant-design-vue
```

完整引入

```js
import Vue from 'vue';
import Antd from 'ant-design-vue';
import App from './App';
import 'ant-design-vue/dist/antd.css'; // 引入样式文件
Vue.config.productionTip = false;

Vue.use(Antd);

/* eslint-disable no-new */
new Vue({
  el: '#app',
  components: { App },
  template: '<App/>',
});
```

以上代码便完成了Antd的引入。需要注意的是，样式文件需要单独引入

局部导入组件

```js
import Vue from 'vue';
import { Button, message } from 'ant-design-vue';
import App from './App';

Vue.config.productionTip = false;

/* v1.1.2 */
Vue.component(Button.name, Button);
Vue.component(Button.Group.name, Button.Group);

/* v1.1.3+ 自动注册Button下组件，如Button.Group */
Vue.use(Button);

Vue.prototype.$message = message;

/* eslint-disable no-new */
new Vue({
  el: '#app',
  components: { App },
  template: '<App/>',
});
```

> 你可以在左侧菜单选用更多组件
>

可以通过以下的写法来按需加载组件：

```js
import Button from 'ant-design-vue/lib/button';
import 'ant-design-vue/lib/button/style'; // 或者 ant-design-vue/lib/button/style/css 加载 css 文件
```

如果你使用了 babel，那么可以使用 `babel-plugin-import` 来进行按需加载，加入这个插件后，你可以仍然这么写：

```js
import { Button } from 'ant-design-vue';
```

插件会帮你转换成 `ant-design-vue/lib/xxx` 的写法。另外此插件配合 `style` 属性可以做到模块样式按需自动加载。

> 注意：`babel-plugin-import` 的 `style` 属性除了引入对应组件的样式，也会引入一些必要的全局样式。如果你不需要它们，建议不要使用此属性。你可以通过 `import 'ant-design-vue/dist/antd.css'` 手动引入，并覆盖全局样式。

















 
