Se usa 
[express-handlebars](https://github.com/ericf/express-handlebars#basic-usage)
donde en general se ponen tres: {{{  y  tres de cierre }}} para marcar las variables. 


# Helpers

var exphbs = require('express-handlebars');
        //add compare
        //console.log(':'+Object.getOwnPropertyNames(exphbs)); 
        //use: {{#compare unicorns ponies operator="<"}}
        hbs = exphbs.create({
            // Specify helpers which are only registered on this instance.
            helpers: {
                  compare: function(lvalue, rvalue, options) {                    
                        if (arguments.length < 3)
                            throw new Error("Handlerbars Helper 'compare' needs 2 parameters");

                        operator = options.hash.operator || "==";                      
                        //console.log('Comparando '+lvalue+operator+rvalue);

                        var operators = {
                            '==':       function(l,r) { return l == r; },
                            '===':      function(l,r) { return l === r; },
                            '!=':       function(l,r) { return l != r; },
                            '<':        function(l,r) { return l < r; },
                            '>':        function(l,r) { return l > r; },
                            '<=':       function(l,r) { return l <= r; },
                            '>=':       function(l,r) { return l >= r; },
                            'typeof':   function(l,r) { return typeof l == r; },
                            'mod0':     function(l,r) { return (l % r)==0; }
                            
                        }

                        if (!operators[operator])
                            throw new Error("Handlerbars Helper 'compare' doesn't know the operator "+operator);

                        var result = operators[operator](lvalue,rvalue);

                        if( result ) {
                            return options.fn(this);
                        } else {
                            return options.inverse(this);
                        }

                  },
                  math: function(lvalue, operator, rvalue, options) {
                            lvalue = parseFloat(lvalue);
                            rvalue = parseFloat(rvalue);
                                
                            return {
                                "+": lvalue + rvalue,
                                "-": lvalue - rvalue,
                                "*": lvalue * rvalue,
                                "/": lvalue / rvalue,
                                "%": lvalue % rvalue
                            }[operator];
                  },
                  formatNumber: function(value){
                    return value.toString().replace(/(\d)(?=(\d\d\d)+(?!\d))/g, "$1.");
                  }           
                },
            defaultLayout:'layout'
        });