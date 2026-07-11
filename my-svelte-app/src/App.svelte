<script>
let count = 0;
let name = '';

let task='';
let todos = ['one','two','three'];

function addTodo(){
  if(task!=''){
    todos =[...todos,task];
    task ='';
  }
}

function deleteTodo(index){
  todos = todos.filter((x)=>todos[index] !== x )
}
</script>

<p>todos</p>

<input bind:value={task} placeholder='enter task' />

<button on:click={addTodo} >add todo</button>

<ul>
{#each todos as todo,index}
<li  >{todo} <button on:click={()=> deleteTodo(index)}>del </button> </li>
{/each}
</ul>

<h1>welcome</h1>

<input type='text' placeholder='enter your name' bind:value={name} />

<p>your name is {name}</p>

<button on:click ={() => name=''}>reset name </button>

<h1>This is counter app</h1>

{#if count === 0}
  <p>count is zero</p>
{:else}
  <p> count : {count}</p>
{/if}


<button on:click = {() => count++}>
+add
</button>

<button on:click= {() => {
  if(count <= 0){
    count = 0;
  }else {
    count--;
  }
} }>
-sub
</button>

<button on:click ={() => count = 0}>
reset
</button>