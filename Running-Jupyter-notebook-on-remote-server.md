Use jupyter remotely on IBEX! :bowtie: 

You also can download [this pdf file](https://github.com/Elizabeth1997/Play-with-Ibex/blob/master/ibex.pdf) which contains all necessary operations you need to run jupyter notebook remotely!
<h2>set up on IBEX</h2>
<ol>
<li>conda create an environment you need;</li>
<li>conda activate "the name of env";</li>
<li>install jupyter by "pip install jupyter"; </li>
<li>run jupyter by "jupyter notebook" then pay attention to the ip address where jupyter is running, usually is http://localhost:8889/, then shut down the jupyter;</li>
<li>go to the home directory and edit .bash_aliases file by adding this command <b>onb="nohup jupyter notebook --no-browser --port=8888 >log.notebook 2>&1 &"</b></li>

[more 2>&1 explanation could be found here](https://www.brianstorti.com/understanding-shell-script-idiom-redirect/)
👍 
| Argument  | Explanation  |
| :-------------: | :-------------: |
| nohup  | the process will keep running even you logout the remote server |
| --no-browser  | Jupyter won't start a browser  |
| --port=8888  | assign Jupyter's running address  |
| >log.notebook  | redirect the output shown on the screen to file log.notebook  |
| 2>&1  | redirect the stderr(2) to the same place where the stdout(1) is redirected (log.notebook)  |

<li>run "source .bash_aliases" to make it work</li>
<li>run "onb"</li>
</ol>
<h2>set up on your own laptop/workstation</h2>
<ol>
	<li>map the remote ip address to your localhost by ssh connection</li>
	<li>edit ~/.bash_aliases file and add <b>onb="ssh -N -f -L localhost:8882:localhost:8889 username@vlogin.ibex.kaust.edu.sa"</b>(the former represents the ip address you're going to use on your local broswer to run jupyter while the latter indicates the remote ip address where the jupyter is running in reality, which should be exactly same with the address you saw when you ran jupyter on the remote server by command "jupyter notebook")</li>
	<li>also "source ~/.bash_aliases"</li>
	<li>run "onb" and then open broswer and enter "localhost:8882" to locally use jupyter running remotely!</li>
</ol>
That is! 😉 