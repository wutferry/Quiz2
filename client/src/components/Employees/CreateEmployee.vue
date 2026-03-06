<template>
    <div>
        <h1>สร้างพนักงานใหม่</h1>
        <form v-on:submit.prevent="createEmployee">
            <p>ชื่อ: <input type="text" v-model="employee.firstName"></p>
            <p>นามสกุล: <input type="text" v-model="employee.lastName"></p>
            <p>email: <input type="email" v-model="employee.email"></p>
            <p>ตำแหน่ง: <input type="text" v-model="employee.position"></p>
            <p>เงินเดือน: <input type="number" v-model="employee.salary"></p>
            <p><button type="submit">สร้าง</button></p>
        </form>
    </div>
</template>

<script>
import EmployeesService from '../../services/EmployeesService'

export default {
    data () {
        return {
            employee: {
                firstName: '',
                lastName: '',
                email: '',
                position: '',
                salary: 0
            }
        }
    },
    methods: {
        async createEmployee () {
            try {
                await EmployeesService.post(this.employee)
                this.$router.push({
                    name: 'employees'
                })
            } catch (err) {
                console.log(err)
            }
        }
    }
}
</script>

<style scoped>
</style>
