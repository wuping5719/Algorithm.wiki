**# 1.二维数组中查找**
<p>&nbsp; &nbsp; &nbsp;&nbsp;本题出自《剑指offer 名企面试官精讲典型编程题》面试题3。</p>
<p>&nbsp; &nbsp; &nbsp; 题目3：在一个二维数组中，每一行都按照从左到右递增的顺序排序，每一列按照从上到下递增的顺序排序。请完成一个函数，输入一个这样的二维数组和整数，判断数组中是否含有该整数。</p>
<p>&nbsp; &nbsp; &nbsp; 例如下面的二维数组就是每行每列递增排序。如果在数组中查询7，则返回true；如果查找数字14，由于数组中不包含14，则返回false。</p>
<p>&nbsp; &nbsp; &nbsp; 解决方法分析：</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 首先我们选取二维数组左下角的数字8，由于8大于7，并且8还是第四行的第一个数，因此数字7不可能出现在8所在的行，于是我们把这一行从需要考虑的区域中剔除，之后需要分析的只剩下3行。在剩下的矩阵中，位于左下角的数字是4，4小于7，可以把4所在的列从需要考虑的区域中剔除。接下来只需要分析剩下的3行3列即可。同理，可以照之前处理方式继续处理。</p>
<p>&nbsp; &nbsp; &nbsp; 处理过程如下图所示：</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160407205044317?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;注：矩阵灰色区域为下一步要查找的范围，绿色为所要查找的数字。</p>
<p>&nbsp; &nbsp; &nbsp; 整个算法的逻辑：</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; 首先选取数组左下角的数字。如果该数字等于要查找的数字，查找过程结束；如果该数字大于要查找的数字，剔除这个数字所在的行；如果该数字小于要查找的数字，剔除这个数字所在的列。也就是说，每次剔除一行或一列来缩小查找范围，直至找到要查找的数字，或者查找对应数字失败！</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; 当然除了选择左下角的数字外，也可以选择右上角的数字，查找方法类似。</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; 下面我以Java为编程语言，展示上述算法的处理过程。</p>
<div class="cnblogs_code" onclick="cnblogs_code_show('f6befe0c-f4d8-47d3-aff0-a9d4516c69e3')"><img id="code_img_closed_f6befe0c-f4d8-47d3-aff0-a9d4516c69e3" class="code_img_closed" src="http://images.cnblogs.com/OutliningIndicators/ContractedBlock.gif" alt="" /><img id="code_img_opened_f6befe0c-f4d8-47d3-aff0-a9d4516c69e3" class="code_img_opened" style="display: none;" onclick="cnblogs_code_hide('f6befe0c-f4d8-47d3-aff0-a9d4516c69e3',event)" src="http://images.cnblogs.com/OutliningIndicators/ExpandedBlockStart.gif" alt="" />
<div id="cnblogs_code_open_f6befe0c-f4d8-47d3-aff0-a9d4516c69e3" class="cnblogs_code_hide">
<pre><span style="color: #008080;"> 1</span> <span style="color: #0000ff;">package</span><span style="color: #000000;"> array;
</span><span style="color: #008080;"> 2</span> 
<span style="color: #008080;"> 3</span> <span style="color: #008000;">/**</span>
<span style="color: #008080;"> 4</span> <span style="color: #008000;"> * </span><span style="color: #808080;">@author</span><span style="color: #008000;"> WuPing
</span><span style="color: #008080;"> 5</span> <span style="color: #008000;"> * </span><span style="color: #808080;">@version</span><span style="color: #008000;"> 2016年4月7日 下午7:11:44
</span><span style="color: #008080;"> 6</span>  <span style="color: #008000;">*/</span>
<span style="color: #008080;"> 7</span> 
<span style="color: #008080;"> 8</span> <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">class</span><span style="color: #000000;"> FindInPartiallySortedMatrix {
</span><span style="color: #008080;"> 9</span> 
<span style="color: #008080;">10</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> <span style="color: #0000ff;">boolean</span> FindNumber(<span style="color: #0000ff;">int</span>[] matrix, <span style="color: #0000ff;">int</span> rows, <span style="color: #0000ff;">int</span><span style="color: #000000;"> columns,
</span><span style="color: #008080;">11</span>         <span style="color: #0000ff;">int</span><span style="color: #000000;"> number) {
</span><span style="color: #008080;">12</span>     <span style="color: #0000ff;">boolean</span> found = <span style="color: #0000ff;">false</span><span style="color: #000000;">;
</span><span style="color: #008080;">13</span>     <span style="color: #0000ff;">if</span> (matrix != <span style="color: #0000ff;">null</span> &amp;&amp; rows &gt; 0 &amp;&amp; columns &gt; 0<span style="color: #000000;">) {
</span><span style="color: #008080;">14</span>         <span style="color: #008000;">//</span><span style="color: #008000;">以二维数组左下角的数为查找比对标准</span>
<span style="color: #008080;">15</span>         <span style="color: #0000ff;">int</span> row = rows - 1<span style="color: #000000;">;
</span><span style="color: #008080;">16</span>         <span style="color: #0000ff;">int</span> column = 0<span style="color: #000000;">;
</span><span style="color: #008080;">17</span>         <span style="color: #0000ff;">while</span> (row &gt;= 0 &amp;&amp; column &lt;<span style="color: #000000;"> columns) {
</span><span style="color: #008080;">18</span>         <span style="color: #0000ff;">if</span> (matrix[row * columns + column] ==<span style="color: #000000;"> number) {
</span><span style="color: #008080;">19</span>             found = <span style="color: #0000ff;">true</span><span style="color: #000000;">;
</span><span style="color: #008080;">20</span>             <span style="color: #0000ff;">break</span><span style="color: #000000;">;
</span><span style="color: #008080;">21</span>         } <span style="color: #0000ff;">else</span> <span style="color: #0000ff;">if</span> (matrix[row * columns + column] &gt;<span style="color: #000000;"> number) {
</span><span style="color: #008080;">22</span>             --<span style="color: #000000;">row;
</span><span style="color: #008080;">23</span>         } <span style="color: #0000ff;">else</span><span style="color: #000000;"> {
</span><span style="color: #008080;">24</span>             ++<span style="color: #000000;">column;
</span><span style="color: #008080;">25</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">26</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">27</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">28</span>     <span style="color: #0000ff;">return</span><span style="color: #000000;"> found;
</span><span style="color: #008080;">29</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">30</span> 
<span style="color: #008080;">31</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> <span style="color: #0000ff;">void</span> Test(String testName, <span style="color: #0000ff;">int</span>[] matrix, <span style="color: #0000ff;">int</span><span style="color: #000000;"> rows,
</span><span style="color: #008080;">32</span>         <span style="color: #0000ff;">int</span> columns, <span style="color: #0000ff;">int</span> number, <span style="color: #0000ff;">boolean</span><span style="color: #000000;"> expected) {
</span><span style="color: #008080;">33</span>     <span style="color: #0000ff;">if</span>(testName != <span style="color: #0000ff;">null</span><span style="color: #000000;">) {
</span><span style="color: #008080;">34</span>         System.out.print(testName + " begins: "<span style="color: #000000;">);
</span><span style="color: #008080;">35</span>         <span style="color: #0000ff;">boolean</span> result =<span style="color: #000000;"> FindNumber(matrix, rows, columns, number);
</span><span style="color: #008080;">36</span>         <span style="color: #0000ff;">if</span>(result ==<span style="color: #000000;"> expected) {
</span><span style="color: #008080;">37</span>         System.out.print("Passed."<span style="color: #000000;">);
</span><span style="color: #008080;">38</span> <span style="color: #000000;">            System.out.println();
</span><span style="color: #008080;">39</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">40</span>         <span style="color: #0000ff;">else</span><span style="color: #000000;"> {
</span><span style="color: #008080;">41</span>         System.out.print("Failed."<span style="color: #000000;">);
</span><span style="color: #008080;">42</span> <span style="color: #000000;">            System.out.println();
</span><span style="color: #008080;">43</span> <span style="color: #000000;">        }
</span><span style="color: #008080;">44</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">45</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">46</span>     
<span style="color: #008080;">47</span>     <span style="color: #0000ff;">public</span> <span style="color: #0000ff;">static</span> <span style="color: #0000ff;">void</span><span style="color: #000000;"> main(String[] args) {
</span><span style="color: #008080;">48</span>     <span style="color: #008000;">//</span><span style="color: #008000;">此处以一维数组加行数和列数的形式表示二维数组</span>
<span style="color: #008080;">49</span>     <span style="color: #0000ff;">int</span>[] matrix = {1, 3, 6, 9, 2, 5, 7, 11, 4, 10, 13, 16, 8, 12, 15, 18<span style="color: #000000;">};
</span><span style="color: #008080;">50</span>     
<span style="color: #008080;">51</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数在二维数组中，但不在左上角或右下角</span>
<span style="color: #008080;">52</span>     Test("Test1", matrix, 4, 4, 7, <span style="color: #0000ff;">true</span><span style="color: #000000;">);
</span><span style="color: #008080;">53</span>     
<span style="color: #008080;">54</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数不在二维数组中，但在数组范围内</span>
<span style="color: #008080;">55</span>     Test("Test2", matrix, 4, 4, 14, <span style="color: #0000ff;">false</span><span style="color: #000000;">);
</span><span style="color: #008080;">56</span>     
<span style="color: #008080;">57</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数在二维数组左上角</span>
<span style="color: #008080;">58</span>     Test("Test3", matrix, 4, 4, 1, <span style="color: #0000ff;">true</span><span style="color: #000000;">);
</span><span style="color: #008080;">59</span>     
<span style="color: #008080;">60</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数在二维数组右下角</span>
<span style="color: #008080;">61</span>     Test("Test4", matrix, 4, 4, 18, <span style="color: #0000ff;">true</span><span style="color: #000000;">);
</span><span style="color: #008080;">62</span>     
<span style="color: #008080;">63</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数在二维数组范围下界外</span>
<span style="color: #008080;">64</span>     Test("Test5", matrix, 4, 4, 0, <span style="color: #0000ff;">false</span><span style="color: #000000;">);
</span><span style="color: #008080;">65</span>     
<span style="color: #008080;">66</span>     <span style="color: #008000;">//</span><span style="color: #008000;">要找的数在二维数组范围上界外</span>
<span style="color: #008080;">67</span>     Test("Test6", matrix, 4, 4, 20, <span style="color: #0000ff;">true</span><span style="color: #000000;">);
</span><span style="color: #008080;">68</span>     
<span style="color: #008080;">69</span>     <span style="color: #008000;">//</span><span style="color: #008000;">传递的二维数组为空</span>
<span style="color: #008080;">70</span>     Test("Test7", <span style="color: #0000ff;">null</span>, 4, 4, 20, <span style="color: #0000ff;">false</span><span style="color: #000000;">);
</span><span style="color: #008080;">71</span>     
<span style="color: #008080;">72</span> <span style="color: #000000;">    }
</span><span style="color: #008080;">73</span> 
<span style="color: #008080;">74</span> }</pre>
</div>
</div>
<p>&nbsp;&nbsp;代码执行结果如下：</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160407210041383?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></p>