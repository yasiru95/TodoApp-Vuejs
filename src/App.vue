<template>
  <div class="container">
    <h1>📝 Todo List</h1>

     <div class="input-group">
      <input
        v-model="searchQuery"
        @keyup.enter="searchTodo"
        placeholder="Search a task..."
      />
      <button @click="searchTodo">Search</button>
    </div>

    <div class="input-group">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Enter a task..."
      />
      <button @click="addTodo">Add</button>
    </div>

    <ul>
      <li v-for="todo in filteredTodos" :key="todo.id">
        <span
         :class="{ done: todo.completed }"
          @click="toggleTodo(todo.id)"
        >
          {{ todo.text }}
        </span>

        <div class="actions">
        <button @click="toggleTodo(todo.id)">
        {{ todo.completed ? "Undo" : "Done" }}
        </button>

        <button @click="removeTodo(todo.id)">
        ❌ Delete
        </button>
        </div>
      
      </li>
    </ul>

    <p v-if="todos.length === 0">No tasks yet!</p>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed  } from "vue";
import Todo from "./models/todoModel";

const newTodo = ref("");
const searchQuery = ref("");
const todos = ref([]);

// Load from localStorage
onMounted(() => {
  const saved = localStorage.getItem("todos");
  console.log("Loaded todos from localStorage:", saved);
  if (saved) {
    todos.value = JSON.parse(saved);
  }
});

// Save automatically
watch(todos, (val) => {
  console.log("Saving todos to localStorage:", val);
  localStorage.setItem("todos", JSON.stringify(val));
}, { deep: true });

// Add todo
const addTodo = () => {
  const id = Math.random().toString(36).substring(2, 10);
  console.log("Adding todo:", newTodo.value + " with id: " + id);
  if (newTodo.value.trim() === "") return;

  todos.value.push(new Todo(newTodo.value, false, id));
  console.log("Current todos:", todos.value);


  newTodo.value = "";
};

// Toggle
const toggleTodo = (id) => {
  const todo = todos.value.find(t => t.id === id);
  console.log("Toggling todo with id:", todo)
  if (todo) todo.toggle (); // Call the method on the instance
};

// Delete
const removeTodo = (id) => {
    if (!confirm("Are you sure?")) return;
  todos.value = todos.value.filter(t => t.id !== id);
  
};

// Search
const filteredTodos = computed(() => {
  console.log("Filtering todos with query:", searchQuery.value);
  return todos.value.filter(todo =>
    todo.text.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});

// const filteredTodos = () => {
//   console.log("Search triggered with query:", searchQuery.value);
//   todos.value.filter(todo =>
//     todo.text.toLowerCase().includes(searchQuery.value.toLowerCase()))
//   // The computed property will automatically update the displayed list
// }
</script>

<style>
.container {
  max-width: 500px;
  margin: auto;
  font-family: Arial;
  text-align: center;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.actions {
  display: flex;
  gap: 10px;
}
input {
  flex: 1;
  padding: 10px;
}

button {
  padding: 10px;
  cursor: pointer;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  margin: 10px 0;
  background: #f3f3f3;
  padding: 10px;
  border-radius: 8px;
}

 .done {
  color: white;
  background-color: green;
}

.delete {
  background: red;
  color: white;
  border: none;
}
</style>