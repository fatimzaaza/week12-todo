<template>
  <h3>To-Do ⏳</h3>
  <form @submit.prevent="storeTodo(todo)">
    <input v-model="todo.text" type="text" name="text" />
    <button :disabled="!todo.text" type="submit" style="margin: 0 8px;">Add</button>
  </form>
  <div>
    <ul>
      <li v-for="pendingTodo in pendingTodos" :key="pendingTodo.id" style="margin: 8px 0">
        <span v-if="editingId !== pendingTodo.id" style="margin: 0 8px;">{{ pendingTodo.text }}</span>
        <input 
          v-else 
          v-model="editText" 
          type="text" 
          style="margin: 0 8px; padding: 4px;"
          @keydown.enter="saveEdit(pendingTodo.id)"
          @keydown.escape="cancelEdit"
          autofocus
        />
        <button 
          v-if="editingId !== pendingTodo.id"
          @click="startEdit(pendingTodo)" 
          style="margin: 0 4px;"
        >✏️</button>
        <button 
          v-else
          @click="saveEdit(pendingTodo.id)" 
          style="margin: 0 4px;"
        >💾</button>
        <button 
          v-if="editingId !== pendingTodo.id"
          @click="updateTodo({ ...pendingTodo, isCompleted: true})" 
          style="margin: 0 4px;"
        >✅</button>
        <button 
          v-if="editingId !== pendingTodo.id"
          @click="destroyTodo(pendingTodo.id)"
        >❌</button>
        <button 
          v-else
          @click="cancelEdit"
          style="margin: 0 4px;"
        >❌</button>
      </li>
    </ul>
  </div>
</template>

<script>
import { mapActions, mapState } from 'pinia';
import { useTodos } from '@/stores/todos';

export default {
  data: () => ({
    todo: {
      id: null,
      text: null,
      isCompleted: false
    },
    editingId: null,
    editText: ''
  }),
  computed: {
    ...mapState(useTodos, [
      'pendingTodos', 
      'completedTodos'
    ])
  },
  methods: {
    ...mapActions(useTodos, [
      'storeTodo', 
      'updateTodo',
      'destroyTodo'
    ]),
    startEdit(pendingTodo) {
      this.editingId = pendingTodo.id;
      this.editText = pendingTodo.text;
    },
    saveEdit(id) {
      if (this.editText.trim()) {
        this.updateTodo({ 
          id, 
          text: this.editText, 
          isCompleted: false 
        });
        this.editingId = null;
        this.editText = '';
      }
    },
    cancelEdit() {
      this.editingId = null;
      this.editText = '';
    }
  }
}
</script>