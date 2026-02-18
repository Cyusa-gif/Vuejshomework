<template>
  <div>
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link> |
      <router-link to="/wrongpage">Wrong Page</router-link>
    </nav>

    <router-view />
  </div>
</template>
