| Command | Description | I+I | I+F | I+S | I+L | F+I | F+F | F+S | F+L | S+I | S+F | S+S | S+L | L+I | L+F | L+S | L+L |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| § | get from array, concatenate | concatenate | - | get_char | get_elem | - | - | - | - | get_char | - | - | - | get_elem | - | - | i.m. |
| ▬ | reverse power | pow(b, a) | pow(b, a) | - | i.m. | pow(b, a) | pow(b, a) | - | i.m. | - | - | - | - | i.m. | i.m. | - | - |
| # | power | pow(a, b) | pow(a, b) | - | i.m. | pow(a, b) | pow(a, b) | - | i.m. | - | - | - | - | i.m. | i.m. | - | - |
| % | modulo, slice | a % b | a % b | b[::n] | b[::n] | a % b | a % b | - | - | - | - | - | - | i.m. | i.m. | - | - |
| * | multiply, repeat, cartesian | a*b | a*b | a*b | a*b | a*b | a*b | int(a)*b | - | a*b | a*int(b) | product as string | product as string | i.m. | i.m. | product as list | product(a, b) |
| + | add | a+b | a+b | str(a)+b | i.m. | a+b | a+b | str(a)+b | i.m. | a+str(b) | a+str(b) | a+b | i.m. | i.m. | i.m. | i.m. | a+b |
| , | b-a |
| - | subtract | a-b | a-b | - | i.m. | a-b | a-b | - i.m. | - | - | a without b's chars | a without b's chars | i.m. | i.m. | a without b's chars | a without b's elements |
| . | b*a |
| / | divide, split | a//b | a/b | - | i.m. | a/b | a/b | - | i.m. | split to chunks of size b | - | - | - | i.m. | i.m. | - | intersection(a, b) | 
| < | less than, slice less | a<b | a<b | b[:a] | b[:a] | a<b | a<b | - | - | a[:b] | - | - | - | a[:b] | - | - | - |
| = | equal, index | a==b | a==b | - | b.index(a) | a==b | a==b | - | b.index(a) | - | - | find or equal | b.index(a) | a.index(b) | a.index(b) | a.index(b) | a.index(b) |
| > | greater than, slice greater | a>b | a>b | b[a+1:] | b[a+1:] | a>b | a>b | - | - | a[b+1:] | - | - | - | a[b+1:] | - | - | - |
| ^ | zip | - | - | - | - | - | - | - | - | - | - | ''.join(zip(a, b)) | - | - | - | - | zip(a, b) |
| u | join with separator | - | - | - | - | - | - | - | - | - | - | b.join(list(a)) | a.join(b) | - | - | b.join(a) | i.m. | 
| ¡ | not equal | a!=b | - | - | - | - | a!=b | - | - | - | - | a!=b | - | - | - | - | a!=b |
| ╠ | b/a |
| ╧ | contains | str(b) in str(a) | - | str(a) in b | a in b | - | - | str(a) in b | a in b | str(b) in a | str(b) in a | b in a | a in b | b in a | b in a | b in a | b in a |
| ▌ | prepend | int(str(b)+str(a)) | - | str(a)+b | [a]+b | - | - | str(a)+b | [a]+b | str(b)+a | str(b)+a | b+a | [a]+b | [b]+a | [b]+a | [b]+a | - |
| ▐ | append | int(str(a)+str(b)) | - | b+str(a) | b+[a] | - | - | b+str(a) | b+[a] | a+str(b) | a+str(b) | a+b | b+[a] | a+[b] | a+[b] | a+[b] | - |
| Ω | center string/int | str(a).center(b) | - | b.center(a) | i.m. | - | - | - | - | a.center(b) | - | - | - | i.m. | - | - | - |
| ≥ | geq, slice geq | a>=b | a>=b | b[a:] | b[a:] | a>=b | a>=b | - | - | a[b:] | - | - | - | a[b:] | - | - | - |
| ≤ | leq, slice leq | a<=b | a<=b | b[:a+1] | b[:a+1] | a<=b | a<=b | - | - | a[:b+1] | - | - | - | a[:b+1] | - | - | - |
| ÷ | divisible | a%b==0 | - | - | i.m. | - | - | - | - | - | - | - | - | i.m. | - | - | - |