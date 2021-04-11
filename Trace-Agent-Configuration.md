### Trace Agent can be used by java command line with following agent option:<br/>
-javaagent:[path to instrumentator.jar]=[option1]=[value1],[option2]=[value20;value21;value22]

*:For option which allows multiple values, the separator _semi-colon_ (;) is used in Windows, and _colon_ (:) is used in MacOs/Linux.
## Agent Options:<br/>

**precheck**<br/>
&emsp;&emsp;Run agent in precheck mode.<br/>
&emsp;&emsp;_default: false._<br/>

**launch_class**=_className_<br/>
&emsp;&emsp;Test class that can be launched by junit. The agent will start tracing when _launch_class_ is executed.<br/>

**entry_point**=_methodFullName_<br/>
&emsp;&emsp;If launch_class is undefined, option entry_point is required. Entry_point is the method at which the trace is started to build.<br/>
&emsp;&emsp;_[methodFullName]: className.[method_name|method_signature]<br/>
&emsp;&emsp;ex: entry_point=com.sample.Foo.main([Ljava/lang/String;)V_<br/>

**java_home**<br/>
&emsp;&emsp;Java home for jdk7 is required.<br/>

**class_path**=_classpath_<br/>
&emsp;&emsp;Application classpath as a list of class directories, JAR files. Separate class path entries with the path_separator depends on Operating System: MacOs/Linux(:),Windows(;).   <br/>

**working_dir**<br/>
&emsp;&emsp;Project folder.<br/>

**dump_file_path**<br/>
&emsp;&emsp;The file path to store trace data.<br/>

**tcp_port**<br/>
&emsp;&emsp;If tcp_port is defined, agent will connect to TCP port at localhost. Trace data will be written to TCP connection.<br/>
&emsp;&emsp;_default: -1 (disable TCP option)._<br/>

**includes**=_filterExpressions_<br/>
&emsp;&emsp;The classes which are defined by filterExpressions will be included in instrumentation to collect variable runtime values.Separate expressions with the path_separator: MacOs/Linux(:),Windows(;).<br/>
&emsp;&emsp;_Supported filter expressions:_<br/>
&emsp;&emsp;&emsp; _java.util.* : include all types and packages under java.util package._<br/>
&emsp;&emsp;&emsp;  _java.util.*\ : include all types only under java.util package._<br/>
&emsp;&emsp;&emsp;  _java.util.Arrays : include type Arrays only._<br/>
&emsp;&emsp;&emsp;  _java.util.Arrays* : include type Arrays and its inner types._<br/>

**excludes**=_filterExpressions_<br/>
&emsp;&emsp;The classes which are defined by filterExpressions will be filtered when collecting trace.Separate expressions with the path_separator: MacOs/Linux(:),Windows(;).<br/>
&emsp;&emsp;_Supported filter expressions:_<br/>
&emsp;&emsp;&emsp; _java.util.* : include all types and packages under java.util package._<br/>
&emsp;&emsp;&emsp;  _java.util.*\ : include all types only under java.util package._<br/>
&emsp;&emsp;&emsp;  _java.util.Arrays : include type Arrays only._<br/>
&emsp;&emsp;&emsp;  _java.util.Arrays* : include type Arrays and its inner types._<br/>

**includes_file**=_file_path_<br/>
&emsp;&emsp;An alternative option for _includes=filterExpressions_. Filter expressions will be loaded from _file_path_. <br/>

**excludes_file**=_file_path_<br/>
&emsp;&emsp;An alternative option for _excludes=filterExpressions_. Filter expressions will be loaded from _file_path_. <br/>

**varLayer**<br/>
&emsp;&emsp;Specify the deepest layer of an object to collect variable values.<br/>
&emsp;&emsp;_default: 2_<br/>

**stepLimit**<br/>
&emsp;&emsp;The max length of the trace to be collected. When the collected trace exceeds _stepLimit_, the agent will stop tracing. <br/>
&emsp;&emsp;_default: -1 (no limit)_<br/>

**expectedSteps**<br/>
&emsp;&emsp;The agent will stop tracing when the trace size exceeds either _expectedSteps_ or _stepLimit_ . This option only affects in normal run mode _(precheck=false)_. <br/>
&emsp;&emsp;_default: -1 (no limit)_<br/>

**overlong_methods**=_methodFullNames_<br/>
&emsp;&emsp;List of methods which will be over long after instrumentation. For these methods, some less important type of instructions will be discarded during instrumentation.<br/>

**log**=_[debug|info|printProgress|error]_<br/>
&emsp;&emsp;Options to print out log. Separate log types with the path_separator: MacOs/Linux(:),Windows(;).<br/>
_error_: print out exception stack trace. <br/>
_debug_: print out useful debug info. <br/>
<br/>
**require_method_split**<br/>
&emsp;&emsp;Enable applying method splitting function on methods which bytecode exceeds JVM limit after instrumentation.<br/>
&emsp;&emsp;_default: false._<br/>

**trace_recorder**=_[FILE|SQLITE3|MYSQL]_<br/>
&emsp;&emsp suggest which method to store the trace file. 

**avoid_proxy_tostring**<br/>
&emsp;&emspDurring tracing process, method toString of objects will be called when building variable value for each step, this might change the program execution. We provide option _avoid_proxy_tostring_ to notify agent not to call toString() method on a proxy object. <br/>
&emsp;&emsp;_default: false_.<br/>

**code_range**<br/>=_className.methodName.startLine.endLine(;/:)className.methodName.startLine.endLine_<br/>
&emsp;&emsp;Define the range of code in application to record in trace.