<template>
 <div>
    <h1>แก้ไขข้อมูลพนักงาน</h1>
    <form v-on:submit.prevent="editEmployee">
        <p>ชื่อ: <input type="text" v-model="employee.firstName"></p>
        <p>นามสกุล: <input type="text" v-model="employee.lastName"></p>
        <p>email: <input type="email" v-model="employee.email"></p>
        <p>ตำแหน่ง: <input type="text" v-model="employee.position"></p>
        <p>เงินเดือน: <input type="number" v-model="employee.salary"></p>
        <p><button type="submit">บันทึก</button></p>
    </form>
 </div>
</template>

<script>
import EmployeesService from '../../services/EmployeesService';

export default {
  data(){
    return{
      employee: null
    }
  },
  methods:{
    async editEmployee(){
      await EmployeesService.put(this.employee)
      this.$router.push({
        name: 'employees'
      })
    }
  },
  async created(){
    try{
      this.employee = (await EmployeesService.show(this.$route.params.employeeId)).data
      console.log('edit employee: '+ this.employee)
    }catch{
      console.log('error')
    }
  }
}
</script>

<style scoped>
</style>
