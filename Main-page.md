<h2>Welcome to the wiki</h2>
<h2><strong>BOM:</strong></h2>
<h2>3d printed parts</h2>
<p>Please print the newest version located in folder stable or get the STLs&nbsp; from STL folder on github.</p>
<p>You can edit and tweak the files here: <a href="https://cad.onshape.com/documents/b3c1199856b12aa9a28603eb/w/a9a976ad83ac583be5dcaa99/e/533496b5d4947bf780cb02f0">Here</a></p>
<h2>Electronics and hardware</h2>
<p>- might change further in development</p>
<ul>
<ul>
<li><a href="https://www.aliexpress.com/item/33048962331.html?spm=a2g0o.search0303.0.0.789c553665f0a7&amp;algo_pvid=e3233321-abd2-4204-9bb5-541e24e18778&amp;algo_expid=e3233321-abd2-4204-9bb5-541e24e18778-0&amp;btsid=2100bb4916143297686067991ed525&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">TTGO T-display</a></li>
<li><a href="https://www.aliexpress.com/item/32340949017.html?spm=a2g0o.productlist.0.0.2c543357BdyNy1&amp;algo_pvid=2966f4e2-bcba-483c-a28e-3dbabee5240b&amp;algo_expid=2966f4e2-bcba-483c-a28e-3dbabee5240b-0&amp;btsid=2100bb4716143298209287501e8f63&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">GY-521 MPU6050 Gyro</a></li>
<li><a href="https://www.aliexpress.com/item/1900206163.html?spm=a2g0o.productlist.0.0.899a7352QIz6iH&amp;algo_pvid=dd806e5d-f243-463e-8911-e064b97fb3b3&amp;algo_expid=dd806e5d-f243-463e-8911-e064b97fb3b3-0&amp;btsid=0b0a050b16143299352953017e6426&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">49E Hall sensor</a></li>
<li><a href="https://www.aliexpress.com/item/1005001410127169.html?spm=a2g0o.productlist.0.0.42776a6d3o3RZ0&amp;algo_pvid=436a74ad-7f26-45da-9015-49a9d881010a&amp;algo_expid=436a74ad-7f26-45da-9015-49a9d881010a-0&amp;btsid=2100bdd516143300446062313ef637&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">5x5x2mm magnet</a> or any other, just dont forget to adjust it in onshape</li>
<li><a href="https://www.aliexpress.com/item/1005001615918009.html?spm=a2g0o.productlist.0.0.78ab53bajwOab6&amp;algo_pvid=f1b7cdad-a232-439f-a2d9-f30e3a957e7d&amp;algo_expid=f1b7cdad-a232-439f-a2d9-f30e3a957e7d-5&amp;btsid=0b0a119a16143301714608739efea4&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">2mm rod for trigger rubber band attachment, got mine from dvd drive</a></li>
<li>3x35mm rod as axis for trigger, got mine from dvd drive</li>
<li>8x M3x8 (ISO 7380) - 4 for handle - main body attachment; 2 for lid; 2 for menu buttons</li>
<li>a few m3 washers under the trigger</li>
<li>2x M2.5x3,5 for attaching IMU, got mine from old laptop</li>
<li>rubber band - small, cca 25mm dia.</li>
<li>a few wires</li>
<li>3x <a href="https://www.aliexpress.com/item/32985595507.html?spm=a2g0s.9042311.0.0.27424c4dkSIMJW">soft pushbutton</a></li>
<li>some small piece of PCB <a href="https://www.aliexpress.com/item/32885936336.html?spm=a2g0o.productlist.0.0.6ff9674alCktpF&amp;algo_pvid=57c9eae7-02d1-4975-a028-1914398bd1be&amp;algo_expid=57c9eae7-02d1-4975-a028-1914398bd1be-0&amp;btsid=2100bdca16146050292413274eaae0&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">like here</a></li>
<li><a href="https://www.aliexpress.com/item/32929601888.html?spm=a2g0o.productlist.0.0.4e9d53e7y3RyKL&amp;algo_pvid=ef9514f6-a0c0-42ef-87aa-8a9dadeef8e8&amp;algo_expid=ef9514f6-a0c0-42ef-87aa-8a9dadeef8e8-25&amp;btsid=0b0a119a16143303423476306efea0&amp;ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">18650 battery</a></li>
</ul>
</ul>
<p>&nbsp;</p>
<h2>Diagram</h2>
<img src="https://github.com/VitRuzicka/GyroStick/blob/main/img/circ.png">
<p>&nbsp;</p>
<h2>Software</h2>
<p>Not ready yet - stay tuned! I'm playying with IMU and soon releasing beta sw. There will be a esp8266 rx with PPM and SBUS output, connected to esp32 via esp-now&nbsp;</p>
<p>&nbsp;</p>
<p>I am planning to connect this gyrostick to taranis as slave device in order to keep current frsky protocol and to not change any radio protocol, because of this, it will be universal and usable even with flysky radios. There will be atleast two ways to connect the esp rx to radio - PPM and SBUS</p>
<ul>
<ul>DSC port pinout:</ul>
</ul>
<p><img src="http://eklex.cc/wp-content/uploads/2014/10/PPM-jack-pinout.png" width="100" height="250" /></p>
<ul>
<ul>And as it turns out, you can use the HEARTBEAT port in you bay as SBUS IN, I will have to decide if use sbus in bay or ppm in connector. Just set taranis as Master /SBUS module (not sure about the module)</ul>
</ul>
<p><img src="https://blog.seidel-philipp.de/wp-content/uploads/2018/06/frsky_taranisX-lite_remote_controle-16-1024x683.jpg" width="697" height="465" /></p>
<p>&nbsp;</p>