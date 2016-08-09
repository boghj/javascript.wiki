
function Foo(name) {this.name=name;}
var Constructor = function (){};

Constructor.prototype = Foo.prototype;
var instance = new Constructor();
Foo.apply(instance, ['@@name'])
instance.name
