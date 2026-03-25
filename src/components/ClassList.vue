<script>
export default {
  name: "ClassList",
  props: {
    sessions: {
      type: Array,
      required: true,
    },
  },
  methods: {
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString("en-ZA", {
        weekday: "short",
        day: "numeric",
        month: "short",
        year: "numeric",
      });
    },
  },
};
</script>

<template>
  <div>
    <div v-if="sessions.length === 0" class="empty-state">
      <p class="empty-title">No sessions scheduled yet</p>
      <p class="empty-copy">Add your first class and it will appear here.</p>
    </div>

    <div v-else class="session-list">
      <article v-for="session in sessions" :key="session.id" class="session-card">
        <div class="session-info">
          <div class="session-top">
            <span class="session-chip">Fitness Class</span>
            <h3>{{ session.name }}</h3>
          </div>

          <div class="session-meta">
            <p><strong>Coach</strong><span>{{ session.coach }}</span></p>
            <p><strong>Date</strong><span>{{ formatDate(session.date) }}</span></p>
            <p><strong>Time</strong><span>{{ session.time }}</span></p>
            <p><strong>Capacity</strong><span>{{ session.capacity }} spots</span></p>
          </div>
        </div>

        <button
          class="btn-danger"
          @click="$emit('delete-session', session.id)"
        >
          Remove
        </button>
      </article>
    </div>
  </div>
</template>
