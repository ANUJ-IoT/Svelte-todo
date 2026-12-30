
<script>
    import {onMount} from "svelte";

    let todos = $state([]);
    let newTodo = $state("");
    let isLoaded = $state(false);
    let editId = $state(null);

    onMount(()=>{
        todos = JSON.parse(localStorage.getItem("todos")) ?? [];
        isLoaded = true;
    });

    $effect(()=> {
        if(isLoaded)
            localStorage.setItem("todos", JSON.stringify(todos));
    });

    function addTodo(){
        if(newTodo.trim() === "") return ;

        if(editId !== null ){
            const task = todos.find(current => current.id === editId);
            task.title = newTodo;
            editId = null;
        }else{
            todos.push({
            id: Date.now(),
            title: newTodo,
            completed: false
        });
        }
        newTodo = "";
    }

    function cancleEdit(){
        editId = null;
        newTodo = "";
    }

    function deleteTodo(id){
        todos = todos.filter(remaining => remaining.id !== id);
    }

    function markDone(id){
        let task = todos.find(checkIt => checkIt.id === id);
        task.completed = !task?.completed;
    }

    function editTask(id){
        const note = todos.find(task => task.id === id);

        if(!note) return ;

        newTodo = note.title;
        editId = id;
    }
</script>

<div class="h-screen flex items-center justify-center overflow-hidden bg-[url('images/bg.png')] bg-no-repeat bg-cover bg-center text-white font-mono">

    <div class="bg-neutral-900/90 border border-white/10 shadow-xl flex items-center justify-center flex-col w-fit rounded-2xl p-4">
        <form class="m-5"
            onsubmit={(event)=>{
                event.preventDefault();
                addTodo();
            }}>
            <fieldset class="border p-5 rounded-sm">
                <legend class="font-bold">Notter</legend>
                <label for="note">
                    <input type="text" name="note" bind:value={newTodo} placeholder="Enter a task......" class="outline-none border rounded-md p-2">
                </label>
                <button type="submit" class="rounded-md p-2 text-blue bg-green-600 cursor-pointer">{editId ? "Update" : "Add"}</button>

                {#if editId !== null}
                    <button type="button" class="rounded-md p-2 text-blue bg-red-400 cursor-pointer" onclick={cancleEdit}>X</button>
                {/if}
            </fieldset>
        </form>

        <div class="w-full h-100 overflow-auto">
            {#if todos.length > 0}
            {#each todos as list}
                <div class="flex items-center justify-between border p-3 rounded-sm m-5 overflow-auto">
                    <p class="w-100 truncate">{list.title}</p>
                    <span class="flex items-center justify-between w-40">
                        <input type="checkbox" 
                            class="cursor-pointer"
                            checked={list.completed} 
                            onclick={()=>markDone(list.id)} />
                            <button class="cursor-pointer" onclick={()=>editTask(list.id)}>Edit</button>
                            <button class="cursor-pointer" onclick={()=> deleteTodo(list.id)}>Delete</button>
                    </span>
                </div>
            {/each}
        {:else}
            <p>No Task to cover.</p>
        {/if}
        </div>
    </div>
</div>