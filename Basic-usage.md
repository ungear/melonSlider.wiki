#Usage
1. Download the package and link melonSlider.js file

  ```html
  <script src="/js/melonSlider.js"></script>
  ```
2. Create a div element that will contain your images. Set `width` and `height` attributes in accordance with the size of your images. Also set `overflow:hidden` and `position:relative`. Set id for this div. Write img tags with your images inside this div.

  ```html
  <div id='containerId' style="width:600px;height:300px;overflow:hidden;position:relative;">
    <img src="../images/1.png"/>
    <img src="../images/2.png"/>
    <img src="../images/3.png"/>
    <img src="../images/4.png"/>
  </div>
  ```
3. Initialize a slider with options.
  
  ```javascript
  $(document).ready(function(){
    var options = {
      containerId:'containerId',
      autoSlide:true
    };
    var slider = new MelonSlider(options);
  })
  ```
  or
  ```javascript
  window.addEventListener('load',function(){
    var options = {
      containerId:'containerId',
      autoSlide:true
    };
    var slider = new MelonSlider(options);
  });
  ```