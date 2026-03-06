<template>
  <div>
    <h2>ข้อมูลพนักงาน</h2>
    <p><button v-on:click="logout()">ออกจากระบบ</button></p>
    <p><button v-on:click="navigateTo('/employee/create')">สร้างพนักงาน</button></p>
    <h4>จำนวนพนักงาน {{ employees.length }}</h4>
    <div v-for="employee in employees" v-bind:key="employee.id">
      <p>id: {{ employee.id }}</p>
      <p>ชื่อ-นามสกุล: {{ employee.firstName }} - {{ employee.lastName }}</p>
      <p>email: {{ employee.email }}</p>
      <p>ตำแหน่ง: {{ employee.position }}</p>
      <p>เงินเดือน: {{ employee.salary }}</p>
      <p><button v-on:click="navigateTo('/employee/' + employee.id)">ดูข้อมูล</button></p>
      <p><button v-on:click="navigateTo('/employee/edit/' + employee.id)">แก้ไข</button></p>
      <p><button v-on:click="deleteEmployee(employee)">ลบ</button></p>
      <hr>
    </div>
  </div>
</template>

<script>
import EmployeesService from '../../services/EmployeesService'
import { useAuthenStore } from '../../stores/authen'

export default {
  data() {
    return {
      employees: []
    }
  },
  async created() {
    try {
      this.employees = (await EmployeesService.index()).data
      console.log(this.employees)
    } catch (error) {
      console.log(error)
    }
  },
  methods: {
    navigateTo(route) {
      this.$router.push(route);
    },
    async deleteEmployee(employee) {
      const confirmed = confirm('คุณแน่ใจหรือว่าต้องการลบข้อมูลนี้?')
      if (confirmed) {
        await EmployeesService.delete(employee)
        this.refreshData()
      }
    },
    async refreshData() {
      this.employees = (await EmployeesService.index()).data
    },
    logout() {
      const authenStore = useAuthenStore()
      authenStore.logout()
      this.$router.push({
        name: 'login'
      })
    },
  },
};
</script>

<style scoped>
</style>
