
~~~html
<button id="do-edit" type="button" class="btn btn-primary" data-toggle="popover">Edit</button>
<button id="do-add" type="button" class="btn btn-primary" data-toggle="popover">Add</button>
~~~
~~~html
<style>
.popover{ max-width:600px; }
</style>
~~~
~~~html
<script>
$(document).ready(function(){
    var opt_edit = { animation: true, placement : 'top', html : true, content : $("#edit-buttons").html() , trigger: 'focus'};
    var opt_add = { animation: true, placement : 'top', html : true, content : $("#add-buttons").html() , trigger: 'focus'};

    $('#do-edit').popover(opt_edit);
    $('#do-add').popover(opt_add);
});
</script>
~~~

~~~html
<div id="add-buttons" class="btn-group hide" role="group" aria-label="Basic example">
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-header" aria-hidden="true"></i>
  </button>

  <button type="button" class="btn btn-secondary">
    <i class="fa fa-file-text-o" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-map-marker" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-link" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-quote-right" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-picture-o" aria-hidden="true"></i>
  </button>

</div>


<div id="edit-buttons" class="btn-group hidden" role="group" aria-label="Basic example">
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-pencil-square-o" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-trash-o" aria-hidden="true"></i>
  </button>
  <button type="button" class="btn btn-secondary">
    <i class="fa fa-user-secret" aria-hidden="true"></i>
  </button>

</div>
~~~

## 幅

~~~javascript
    $("button.command").map(function(){
        var opt = {
            animation: true,
            placement : 'left', html : true,
            content : $($(this).attr('command')).html() ,
            trigger: 'focus'};
        $(this).popover(opt).on("show.bs.popover", function(){
             $(this).data("bs.popover").tip().css(
                {"width": "400px"});
        });
    });
~~~

## popover のトリガーが動的にDOMに追加される場合

- 大外の要素(`#main`)に対して`button.command` からプロパゲートした `click` をトリガーにする
- popover をつくり、 onで `show.bs.popover` のイベントハンドラを追加してから `show` させる
~~~javascript
    $("#main").on({
      'click': function(){
        var opt = {
            animation: true, placement: 'left', html : true, trigger: 'focus',
            content : $($(this).attr('command')).html() };
         $(this).popover(opt).on("show.bs.popover", function(){
              $(this).data("bs.popover").tip().css( {"width": "400px"});
         }).popover('show');
       }}, "button.command");
~~~

## 条件によってpopoverの内容を変更する

- 例: 先頭のブロックだったら不要なメニューを消す

~~~javascript

    $("#main").on({
      'click': function(){
         var width = "400px";
         var menu = $(this).attr('menu');　　// <button class='command' menu='#command-menu' ....>

         var block = $(this).closest('.element-block'); // ポップオーバーのボタンを含むブロックが複数あります
         var index = $(".element-block").index(block);  // 自分のブロックの並び順を取得

　　　　　// ポップオーバーのメニューを修正
         $(menu).children("button").css('display', 'inline');
         if (index == 0){
            $(menu).children("button.not-first").css('display', 'none');　// 先頭だったら不要なボタンを隠す
         }
         var content = $(menu).html();  // HTML として取得

         if( $(this).data('bs.popover')){
            // すでに popover があったら content を変更する
            $(this).data('bs.popover').options.content = content;
            $(this).popover('show');
         } else {
　　　　　　 var opt = {
               animation: true, placement: 'left', html : true, trigger: 'focus', content : content} ;

            $(this).popover(opt).on({
              "show.bs.popover": function(){
                var tip = $(this).data("bs.popover").tip();
                tip.css({"width": width});
              }
           }).popover('show');
         }
       }}, "button.command");
~~~