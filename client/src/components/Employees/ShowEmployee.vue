<template>
  <div>
    <h1>ข้อมูลพนักงาน</h1>
    <p><button v-on:click="navigateTo('/employees')">กลับ</button></p>
    <p v-if="employee">
      <strong>ID:</strong> {{ employee.id }}<br>
      <strong>ชื่อ-นามสกุล:</strong> {{ employee.firstName }} {{ employee.lastName }}<br>
      <strong>Email:</strong> {{ employee.email }}<br>
      <strong>ตำแหน่ง:</strong> {{ employee.position }}<br>
      <strong>เงินเดือน:</strong> {{ employee.salary }}<br>
    </p>
  </div>
</template>

<script>
import EmployeesService from '../../services/EmployeesService'

export default {
  data () {
    return {
      employee: null
    }
  },
  async created () {
    var employeeId = this.$route.params.employeeId 
    this.employee = (await EmployeesService.show(employeeId)).data
    console.log("created employeeId:", this.employee)
  },
  methods: {
    navigateTo(route) {
      this.$router.push(route)
    }
  }
}
</script>

<style scoped>
</style>
