Download Link: https://assignmentchef.com/product/SOLVED-COMP9032-Lab-0-Gettin

<p></p>
<p>
	<b><span><strong>COMP9032</strong></span></b><b><span><strong> </strong></span></b><b><span><strong>Lab 0</strong></span></b> 
</p>
<p>
	<span><strong>Getting Started with&nbsp;Microchip Studio</strong></span> 
</p>
<p>
	<span><strong>Sept.&nbsp;2025</strong></span>
</p>

	<p>
		<b>1. </b><b>Objective</b> 
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;Install&nbsp;Microchip&nbsp;Studio&nbsp;at&nbsp;home.
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;&nbsp;Learn&nbsp;how to use&nbsp;Microchip studio to debug&nbsp;and&nbsp;run AVR&nbsp;assembly&nbsp;programs.
	</p>
	<p>
		<b>2. Installing</b><b> </b><b>Microchip</b><b> </b><b>Studio</b> 
	</p>
	<p>
		Download the&nbsp;Microchip Studio installer from the following&nbsp;link
	</p>
	<p>
		https://www.microchip.com/en-us/tools-resources/develop/microchip-studio#Downloads.
	</p>
	<p>
		The software&nbsp;is also available on the course website&nbsp;(follow&nbsp;the&nbsp;link&nbsp;References&nbsp;→ Tools →&nbsp;Microchip Studio). There are different types of MCUs.&nbsp;As we&nbsp;will&nbsp;use AVR&nbsp;8-bit&nbsp;MCU (Microcontroller&nbsp;Unit)&nbsp;in our course, make sure you select the&nbsp;AVR <b>8-bit</b><b> </b><b>MCU</b><b> </b>option&nbsp;during&nbsp;installation.
	</p>
	<p>
		Unfortunately,&nbsp;Microchip Studio only supports Windows.&nbsp;If you want to install&nbsp;Microchip&nbsp;Studio on&nbsp;a&nbsp;non-Windows computer, you need to set up&nbsp;a&nbsp;Windows&nbsp;virtual&nbsp;machine.&nbsp;Obtain&nbsp;necessary software for setting&nbsp;up a Windows virtual&nbsp;machine from the following&nbsp;link:
	</p>
	<p>
		https://taggi.cse.unsw.edu.au/FAQ/Windows/ 
	</p>
	<p>
		There are also&nbsp;plenty of resources available online&nbsp;about&nbsp;installing&nbsp;Windows&nbsp;virtual&nbsp;machines.
	</p>
	<p>
		<b>3. Introduction to</b><b> </b><b>Microchip Studio</b> 
	</p>
	<p>
		Below&nbsp;is a short tutorial on&nbsp;how to use&nbsp;Microchip&nbsp;Studio&nbsp;(previously&nbsp;called <i>Atmel Studio</i>).
	</p>
	<p>
		3.1 Start&nbsp;Microchip&nbsp;Studio
	</p>
	<p>
		To start&nbsp;Microchip Studio, double click the&nbsp;Microchip Studio&nbsp;icon,&nbsp;or&nbsp;click&nbsp;on&nbsp;Start&nbsp;→&nbsp;Programs&nbsp;→&nbsp;Microchip&nbsp;Studio&nbsp;7.0.
	</p>
	<p>
		3.2 Create&nbsp;a&nbsp;New&nbsp;Project
	</p>
	<p>
		To create a&nbsp;new&nbsp;project, on the Start&nbsp;Page&nbsp;screen,&nbsp;click&nbsp;the&nbsp;“New&nbsp;Project&nbsp;…”&nbsp;link.&nbsp;The&nbsp;dialog&nbsp;box&nbsp;will appear.
	</p>

<p>
	<span> </span> 
</p>
<p>
	Figure&nbsp;1:&nbsp;New&nbsp;Project
</p>
<p>
	Among&nbsp;the&nbsp;installed&nbsp;programs, select&nbsp;Assembler&nbsp;and&nbsp;enter&nbsp;a&nbsp;project&nbsp;name&nbsp;(e.g. “<i>lab</i><i>_0”</i>),&nbsp;as <span>shown&nbsp;in&nbsp;Figure&nbsp;1.&nbsp;Next, select the&nbsp;project&nbsp;location. This&nbsp;is the&nbsp;location&nbsp;where&nbsp;Microchip Studio&nbsp;will store all files associated with the project.&nbsp;It&nbsp;is&nbsp;good&nbsp;practice to&nbsp;create&nbsp;a&nbsp;separate&nbsp;directory&nbsp;for&nbsp;each lab. After choosing the&nbsp;project software type, name,&nbsp;and&nbsp;location,&nbsp;press&nbsp;“OK”&nbsp;to&nbsp;continue.&nbsp;You will&nbsp;be asked to choose the device for your&nbsp;project. Choose&nbsp;“ATmega2560”&nbsp;from&nbsp;the&nbsp;Device&nbsp;list, as&nbsp;shown&nbsp;in&nbsp;Figure&nbsp;2. Then&nbsp;press&nbsp;“OK” to&nbsp;continue.</span> 
</p>
<p>
	<span> </span> 
</p>
<p>
	Figure 2:&nbsp;Device&nbsp;Selection
</p>
<p>
	Now the project window with a file called&nbsp;main.asm appears,&nbsp;as&nbsp;shown&nbsp;in&nbsp;Figure&nbsp;3.
</p>
<p>
	 
</p>
<p>
	Figure&nbsp;3:&nbsp;Project&nbsp;Window
</p>
<p>
	Replace the sample code&nbsp;(that was automatically generated&nbsp;by the Studio) with&nbsp;your&nbsp;code&nbsp;given&nbsp;in&nbsp;Figure&nbsp;4.
</p>
<p>
	 
</p>
<p>
	Figure 4: Your assembly&nbsp;code
</p>
<p>
	In&nbsp;the&nbsp;assembly&nbsp;code, file&nbsp;m2560def.inc&nbsp;is&nbsp;included.&nbsp;It&nbsp;contains&nbsp;the&nbsp;definitions&nbsp;required&nbsp;by&nbsp;the <span>assembler for the&nbsp;microcontroller. The&nbsp;next step is to build&nbsp;the&nbsp;code&nbsp;(i.e. assemble&nbsp;the&nbsp;assembly&nbsp;program&nbsp;into machine&nbsp;instructions)&nbsp;. This&nbsp;is done&nbsp;by selecting “&nbsp;Build Solution”&nbsp;from&nbsp;the&nbsp;“Build” </span><span>menu&nbsp;(or press&nbsp;F7). The Output window&nbsp;(see&nbsp;Figure 5) then&nbsp;displays&nbsp;the&nbsp;information from&nbsp;the&nbsp;assembler.&nbsp;From this window we can see that the assembly&nbsp;process was completed with&nbsp;no&nbsp;errors&nbsp;and&nbsp;the&nbsp;executable&nbsp;file&nbsp;is&nbsp;12&nbsp;bytes&nbsp;long.</span> 
</p>
<p>
	<span></span> 
</p>
<p>
	Figure&nbsp;5:&nbsp;Build&nbsp;Your&nbsp;Program
</p>
<p>
	Now we can&nbsp;investigate the code execution&nbsp;in the debug&nbsp;mode&nbsp;by&nbsp;selecting&nbsp;“Start&nbsp;Debugging&nbsp;and&nbsp;Break”&nbsp;under the&nbsp;Debug&nbsp;menu.&nbsp;If you are&nbsp;prompted to select a connected tool, select&nbsp;Simulator and&nbsp;try&nbsp;again.&nbsp;Notice&nbsp;that&nbsp;a&nbsp;yellow&nbsp;arrow&nbsp;is&nbsp;pointing&nbsp;to&nbsp;the&nbsp;first&nbsp;instruction&nbsp;“<i>ldi</i><i> </i><i>a</i><i>,</i><i> </i><i>10</i>”&nbsp;in&nbsp;the assembly code window, as shown&nbsp;in&nbsp;Figure 6. This arrow&nbsp;indicates&nbsp;the&nbsp;next&nbsp;instruction&nbsp;to&nbsp;be executed. &nbsp;&nbsp;Before simulation, we&nbsp;may want to set&nbsp;up the&nbsp;Register View&nbsp;so that&nbsp;we&nbsp;can&nbsp;see&nbsp;the <span>value of each register during the&nbsp;program execution.&nbsp;Select&nbsp;Debug</span>→<span>Windows</span>→<span>Processor Status&nbsp;and drag the created window to the right-side window&nbsp;(see&nbsp;Figure&nbsp;6).</span> 
</p>
<p>
	<span></span> 
</p>
<p>
	Figure 6:&nbsp;Start&nbsp;Debugging
</p>
<p>
	The value of each register is&nbsp;initially 0. These&nbsp;registers will&nbsp;be&nbsp;dynamically&nbsp;updated&nbsp;during&nbsp;the <span>program execution. </span><b>You can also assign and</b><b> </b><b>change</b><b> </b><b>values</b><b> </b><b>of these</b><b> </b><b>registers</b><b> </b><b>by</b><b> </b><b>clicking</b><b> </b><b>on the value of a register and entering</b><b> </b><b>a</b><b> </b><b>new value</b><b> </b><b>at</b><b> </b><b>any</b><b> </b><b>time</b><b> </b><b>during</b><b> </b><b>the</b><b> </b><b>simulation</b><span>. You&nbsp;can also change the value&nbsp;display format (binary or&nbsp;hexadecimal&nbsp;or decimal)&nbsp;by&nbsp;right&nbsp;clicking&nbsp;on&nbsp;the value and selecting a format you want to&nbsp;use from&nbsp;the&nbsp;list,&nbsp;as&nbsp;shown&nbsp;in&nbsp;Figure&nbsp;6.</span> 
</p>
<p>
	3.3&nbsp;Run&nbsp;Simulation
</p>
<p>
	There&nbsp;are&nbsp;two&nbsp;commands&nbsp;to&nbsp;single&nbsp;step&nbsp;through&nbsp;the&nbsp;code:&nbsp;“Step&nbsp;Over”&nbsp;F10&nbsp;and&nbsp;“Step&nbsp;Into”&nbsp;F11.&nbsp;The difference between these two commands&nbsp;is that&nbsp;F10 does&nbsp;not&nbsp;trace&nbsp;into&nbsp;subroutines.&nbsp;Since our example does&nbsp;not contain any subroutines, there&nbsp;is&nbsp;no difference&nbsp;between&nbsp;the&nbsp;two&nbsp;here.&nbsp;Now,&nbsp;single step down to the&nbsp;third line&nbsp;of the code&nbsp;by&nbsp;repeatedly&nbsp;pressing&nbsp;the&nbsp;F11&nbsp;key&nbsp;(For&nbsp;some computers&nbsp;you&nbsp;may&nbsp;need&nbsp;to&nbsp;use&nbsp;Fn&nbsp;key&nbsp;to&nbsp;active&nbsp;the&nbsp;function&nbsp;key,&nbsp;e.g.&nbsp;Fn+F11).&nbsp;Notice&nbsp;how&nbsp;the color changes from black to&nbsp;red on the&nbsp;registers when their values&nbsp;are just&nbsp;updated&nbsp;(See&nbsp;Figure&nbsp;7). This&nbsp;makes&nbsp;it easy to&nbsp;identify which&nbsp;register changes&nbsp;its value when an&nbsp;instruction&nbsp;is executed.
</p>
<p>
	 
</p>
<p>
	Figure 7:&nbsp;Single-Step&nbsp;Execution
</p>
<p>
	You can also&nbsp;run the code with&nbsp;breakpoints. To add&nbsp;a&nbsp;breakpoint,&nbsp;move&nbsp;the&nbsp;cursor to&nbsp;the <span>instruction you want to stop on, and right&nbsp;click&nbsp;mouse&nbsp;and&nbsp;select&nbsp;Breakpoint</span><span>→</span><span>Insert&nbsp;Breakpoint.&nbsp;Figure 8 shows a breakpoint&nbsp;(indicated&nbsp;by the&nbsp;red&nbsp;dot)&nbsp;is&nbsp;added&nbsp;on the </span><i>mov</i><i> </i><span>instruction.</span> 
</p>
<p>
	<span></span> 
</p>
<p>
	Figure 8:&nbsp;Setting&nbsp;Breakpoint
</p>
<p>
	Now press the Continue&nbsp;(or&nbsp;F5) button. The&nbsp;simulation will&nbsp;continue&nbsp;and&nbsp;then&nbsp;stop&nbsp;at&nbsp;the → <span>breakpoint, as shown&nbsp;in&nbsp;Figure 9. The breakpoint can&nbsp;be&nbsp;removed/disable&nbsp;by&nbsp;selecting&nbsp;Breakpoint </span>→<span> Delete&nbsp;Breakpoint/Disable&nbsp;Breakpoint.</span> 
</p>
<p>
	<span></span> 
</p>
<p>
	Figure 9:&nbsp;Execution with&nbsp;Breakpoint
</p>
<p>
	To end the debugging session,&nbsp;press “Ctrl+Shift+F5” or selecting&nbsp;Debug&nbsp;→&nbsp;Stop&nbsp;Debugging from&nbsp;the&nbsp;menu.
</p>
<p>
	3.4 Status&nbsp;Register
</p>
<p>
	Each AVR&nbsp;microcontroller&nbsp;has a Status&nbsp;REGister (named as SREG)&nbsp;that&nbsp;keeps&nbsp;eight&nbsp;flags&nbsp;such as&nbsp;C, S&nbsp;and&nbsp;V. &nbsp;The&nbsp;definitions&nbsp;of&nbsp;these&nbsp;flags&nbsp;can&nbsp;be&nbsp;found&nbsp;in&nbsp;Mega2560&nbsp;Data&nbsp;Sheet&nbsp;(page&nbsp;14), <span>which&nbsp;is available on the course website (follow the&nbsp;link&nbsp;References </span><span>→</span><span> Documents </span><span>→ Mega2560 Data Sheet</span><span>. These flags are dynamically&nbsp;updated during the&nbsp;program&nbsp;execution&nbsp;and&nbsp;can&nbsp;also&nbsp;be&nbsp;observed&nbsp;in the&nbsp;Processor Status window. &nbsp;When a flag&nbsp;bit&nbsp;is set, the&nbsp;corresponding&nbsp;bit&nbsp;block&nbsp;is </span><span>highlighted&nbsp;in&nbsp;red.&nbsp;For&nbsp;example, after&nbsp;instruction </span><span>“</span><span>add&nbsp;a,&nbsp;b”&nbsp;is&nbsp;finished,&nbsp;bit&nbsp;0&nbsp;(C)&nbsp;and&nbsp;bit&nbsp;1&nbsp;(Z),&nbsp;are set, as&nbsp;shown&nbsp;in&nbsp;Figure&nbsp;9.</span> 
</p>
<p>
	3.5&nbsp;Entry&nbsp;File
</p>
<p>
	There&nbsp;is only one assembly file (main.asm)&nbsp;in the&nbsp;project.&nbsp;You&nbsp;can&nbsp;add&nbsp;more&nbsp;files&nbsp;into&nbsp;your&nbsp;project&nbsp;by&nbsp;right-clicking on the&nbsp;project&nbsp;name and clicking <i>Add </i>on the drop-down&nbsp;menu, as&nbsp;shown&nbsp;in Figure&nbsp;10. You&nbsp;can&nbsp;then&nbsp;add&nbsp;a&nbsp;new&nbsp;or&nbsp;an&nbsp;existing&nbsp;file.
</p>
<p>
	 
</p>
<p>
	Figure&nbsp;10: Adding&nbsp;More&nbsp;Files&nbsp;to&nbsp;Project
</p>
<p>
	By default,&nbsp;main.asm&nbsp;is the entry file and only the&nbsp;entry&nbsp;file&nbsp;will&nbsp;be&nbsp;built&nbsp;and&nbsp;simulated.&nbsp;To&nbsp;set&nbsp;an&nbsp;assembly file as the entry file, right click&nbsp;on&nbsp;the file&nbsp;and&nbsp;select&nbsp;the <i>Set</i><i> </i><i>As</i><i> </i><i>EntryFile</i><i> </i>option,&nbsp;as shown&nbsp;in&nbsp;Figure&nbsp;11.
</p>
<p>
	 
</p>
<p>
	Figure&nbsp;11: Set&nbsp;Entry&nbsp;File
</p>
<p>
	<b>Note that the work of this</b><b> </b><b>lab will</b><b> </b><b>not</b><b> </b><b>be assessed.</b><b> </b><b>However, </b><b>you are strongly </b><b>recommended to complete</b><b> </b><b>it</b><b> </b><b>in Week</b><b> </b><b>1 and</b><b> </b><b>be</b><b> </b><b>ready f</b><b>or the following</b><b> </b><b>lab exercises.</b> 
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com