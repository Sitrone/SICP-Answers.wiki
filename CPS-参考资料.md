##参考资料  

* [indiana大学关于cps的讲解](https://cgi.soic.indiana.edu/~c311/lib/exe/fetch.php?media=cps-notes.scm)  

* [the little schemer第八章]

* SICP 第四章利用continuation实现的amb  

* [王垠关于cps的notes](http://docs.huihoo.com/homepage/shredderyin/wiki/ContinuationNotes.html)

* [有关延续传递](https://segmentfault.com/a/1190000005682123)  

* [Scheme Continuation 三部曲（一）——深入理解 Continuation](http://blog.sina.com.cn/s/blog_4dff871201018wtz.html)

**一个简单的例子，阶乘**  
```scheme
(define (factorial-cps n k)
  (cond ((= n 1) (k 1))
        (else (factorial-cps (- n 1) (lambda (v) (k (* v n)))))))
```