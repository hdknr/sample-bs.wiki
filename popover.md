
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