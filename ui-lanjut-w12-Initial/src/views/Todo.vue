<template>
  <h3>To-Do ⏳</h3>

  <!-- Form Tambah Todo -->
  <form @submit.prevent="storeTodo(todo)">
    <input v-model="todo.text" type="text" placeholder="Tambah kegiatan..." />
    <button :disabled="!todo.text" type="submit">Add</button>
  </form>

  <div>
    <ul>
      <li v-for="pendingTodo in pendingTodos" :key="pendingTodo.id">

        <!-- MODE EDIT -->
        <template v-if="editId === pendingTodo.id">
          <input v-model="editText" type="text" />
          <button @click="saveEdit(pendingTodo)">💾 Save</button>
          <button @click="cancelEdit">❌ Cancel</button>
        </template>

        <!-- MODE VIEW -->
        <template v-else>
          <span>{{ pendingTodo.text }}</span>
          <button @click="updateTodo({ ...pendingTodo, isCompleted: true })">👍</button>

          <!-- Button Edit -->
          <button @click="startEdit(pendingTodo)">✏️ Edit</button>

          <button @click="destroyTodo(pendingTodo.id)">😒</button>
        </template>

      </li>
    </ul>
  </div>
</template>

<script>
import { useTodos } from '@/stores/todos';
import { mapActions, mapState } from 'pinia';

export default {

  computed: {
    ...mapState(useTodos, [
      'pendingTodos',
    ])
  },

  data: () => ({
    todo: {
      text: null,
      isCompleted: false,
    },

    // Data edit
    editId: null,
    editText: "",
  }),

  methods: {
    ...mapActions(useTodos, [
      'storeTodo',
      'updateTodo',
      'destroyTodo',
    ]),

    startEdit(todo) {
      this.editId = todo.id;
      this.editText = todo.text;
    },

    cancelEdit() {
      this.editId = null;
      this.editText = "";
    },

    saveEdit(todo) {
      this.updateTodo({
        ...todo,
        text: this.editText,
        isCompleted: todo.isCompleted
      });

      this.cancelEdit();
    }
  }
}
</script>
