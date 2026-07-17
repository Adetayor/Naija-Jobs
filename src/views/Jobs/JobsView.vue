<template>
      <h1>Jobs</h1>
      <div v-if="jobs.length">
          <div v-for="job in  jobs" :key="job.id" class="job">
             <router-link :to="{ name: 'jobDetails', params: { id: job.id }}">
                <h2>{{ job.title }}</h2>
            </router-link> 
          </div>
      </div>
      <div v-else>
          <p>Loading jobs...</p>
      </div>
</template>

<script>
export default {
    data() {
      return {
          jobs: [
        //     { title: 'Naija UX Designer', id: 1, details: 'lorem'},
        //     { title: 'Naija Web Developer', id: 2, details: 'lorem'},
        //     { title: 'Naija Vue Developer', id: 3, details: 'lorem'},
        //     { title: 'Naija Machine Learning Expert', id: 4, details: 'lorem'}
       ]
      }
    },
    mounted() {
        fetch('http://localhost:3000/jobs')
        .then(res => res.json())
        .then(data => this.jobs = data)
        .catch(err => console.log(err.message))
    }
}
</script>

<style>
    .job h2{
        background: #f4f4f4;
        border-radius: 10px;
        padding: 20px;
        margin: 10px auto;
        max-width: 600px;
        cursor: pointer;
        color: #444;
    }
    .job h2:hover{
        background: #ddd;
    }
    .job a{
        text-decoration: none;
    }
</style>