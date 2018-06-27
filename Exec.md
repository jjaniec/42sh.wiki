# The process
The main function called in `main()` is `exec_cmd()` - _exec.c:116_.<br>
It creates the struct `t_exec *` and explore the AST.

***

### The AST
It's a binary tree with the user input correctly organized in _nodes_. Example of AST (root at the left):<br>
> `ls -l | wc && pwd ; ls -z || echo 'error'`<br>
> &emsp;&emsp;echo 'error'<br>
> &emsp;||<br>
> &emsp;&emsp;ls -z<br>
> ;<br>
> &emsp;&emsp;pwd<br>
> &emsp; &&<br>
> &emsp;&emsp;&emsp;wc<br>
> &emsp;&emsp;|<br>
> &emsp;&emsp;&emsp;ls -l<br>

It reads from the most bottom-right to the most top-left, starting from the root like this :<br>
1. ;
2. &&
3. |
4. ls -l
5. |
6. wc
7. |
8. &&
9. pwd
10. &&
11. ;
12. ||
13. ls -z
14. ||
15. echo 'error'
16. ||
17. ;

For each node of the AST, we pass by 3 times: **before** **during** and **after**.<br>
There is prefixes for each: **pre_**, **in_**, **post_**.<br>

A function a called at these 3 different moments: `pre_exec()` - _exec_pre_in_post.c:31_ , `in_exec()` - _exec_pre_in_post.c:41_ , `post_exec()` - _exec_pre_in_post.c:63_ .

### The execution

The part that execute commands like `ls -l` is in `in_exec()`, and a function is dedicated to that: `exec_argv()` - _exec_pre_in_post.c:18_ .<br>
It will distribute the `argv **` in the correct function if it's a local file, a PATH file or a builtin respectively in `exec_local()` - _exec.c:51_ , `exec_binary()` - _exec.c:98_ , `exec_builtin()` - _exec.c:74_.<br><br>
The **builtins** will be executed in their respectively function of this format: `builtin_nameofthebuiltin()`<br>
The **PATH files** and **local files** will end in the forking function: `exec_thread()` - _exec_thread.c:48_ . In there, `fork()`, `execve()` and `wait()` happen.