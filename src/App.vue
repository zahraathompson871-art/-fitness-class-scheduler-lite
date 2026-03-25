
<script>
import AddClassForm from "./components/AddClassForm.vue";
import ClassList from "./components/ClassList.vue";

export default {
  name: "App",
  components: {
    AddClassForm,
    ClassList,
  },
  data() {
    return {
      sessions: [
        {
          id: 1,
          name: "Morning Yoga",
          coach: "Lina",
          date: "2026-03-18",
          time: "08:00",
          capacity: 15,
        },
        {
          id: 2,
          name: "Spinning",
          coach: "Jason",
          date: "2026-03-19",
          time: "17:30",
          capacity: 20,
        },
      ],
    };
  },
  computed: {
    totalSessions() {
      return this.sessions.length;
    },
  },
  methods: {
    addSession(newSession) {
      this.sessions.push({
        ...newSession,
        id: Date.now(),
      });
    },
    deleteSession(id) {
      this.sessions = this.sessions.filter((session) => session.id !== id);
    },
  },
};
</script>

<template>
  <div class="app-container">
    <header class="hero">
      <div class="hero-kicker">Studio Planner</div>
      <h1>FlexZone Fitness Scheduler</h1>
      <p>
        Organize high-energy classes, keep your weekly schedule tidy, and track
        every session from one clean dashboard.
      </p>
      <div class="hero-stats">
        <div class="count-box">
          <span class="count-number">{{ totalSessions }}</span>
          <span class="count-label">Total Sessions</span>
        </div>
        <div class="hero-badge">Live Schedule Board</div>
      </div>
    </header>

    <main class="main-grid">
      <section class="panel">
        <div class="panel-heading">
          <div>
            <p class="panel-kicker">Create Session</p>
            <h2>Add New Class</h2>
          </div>
          <div class="panel-icon">+</div>
        </div>
        <AddClassForm @add-session="addSession" />
      </section>

      <section class="panel">
        <div class="panel-heading">
          <div>
            <p class="panel-kicker">Upcoming Lineup</p>
            <h2>Scheduled Classes</h2>
          </div>
          <div class="panel-icon">{{ totalSessions }}</div>
        </div>
        <ClassList :sessions="sessions" @delete-session="deleteSession" />
      </section>
    </main>
  </div>
</template>
