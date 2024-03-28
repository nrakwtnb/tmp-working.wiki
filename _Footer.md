
```python
import ast
import sys

class FunctionCallVisitor(ast.NodeVisitor):
    def __init__(self):
        self.calls = set()
    
    def visit_Call(self, node):
        if isinstance(node.func, ast.Name):
            self.calls.add(node.func.id)
        self.generic_visit(node)

class FunctionDefVisitor(ast.NodeVisitor):
    def __init__(self):
        self.defined_functions = {}
        self.function_calls = {}
    
    def visit_FunctionDef(self, node):
        function_name = node.name
        self.defined_functions[function_name] = node
        
        call_visitor = FunctionCallVisitor()
        call_visitor.visit(node)
        self.function_calls[function_name] = call_visitor.calls

def analyze_module_functions(module_path):
    with open(module_path, 'r') as file:
        module_content = file.read()
    
    tree = ast.parse(module_content)
    visitor = FunctionDefVisitor()
    visitor.visit(tree)
    
    return visitor.defined_functions, visitor.function_calls

def find_unused_functions(defined_functions, function_calls):
    all_functions = set(defined_functions.keys())
    called_functions = set()
    
    for calls in function_calls.values():
        called_functions.update(calls)
    
    return all_functions - called_functions

def main(module_path):
    defined_functions, function_calls = analyze_module_functions(module_path)
    unused_functions = find_unused_functions(defined_functions, function_calls)
    
    print("Defined functions:", defined_functions.keys())
    print("Function calls:", function_calls)
    print("Unused functions:", unused_functions)

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python script.py <module_path>")
    else:
        module_path = sys.argv[1]
        main(module_path)
```