# create a new Foo instance without calling new 
function Foo(name) {this.name=name;}

var Constructor = function (){};

Constructor.prototype = Foo.prototype;

var instance = new Constructor();

Foo.apply(instance, ['@@name'])

