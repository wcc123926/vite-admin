<template>
  <div class="app-container">
    <el-card class="search-card">
      <el-form ref="searchForm" :model="searchForm" :inline="true" label-width="90px">
        <el-form-item label="关键字">
          <el-input
            v-model="searchForm.keyword"
            placeholder="请输入名称或作者"
            clearable
            @keyup.enter.native="handleSearch"
          />
        </el-form-item>
        <el-form-item label="状态">
          <el-select
            v-model="searchForm.status"
            placeholder="请选择状态"
            clearable
          >
            <el-option
              v-for="item in statusOptions"
              :key="item.value"
              :label="item.label"
              :value="item.value"
            />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleSearch">
            <i class="el-icon-search" /> 查询
          </el-button>
          <el-button @click="handleReset">
            <i class="el-icon-refresh" /> 重置
          </el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <el-card class="table-card">
      <div slot="header" class="clearfix">
        <span>
          <el-button type="primary" @click="handleAdd">
            <i class="el-icon-plus" /> 新增
          </el-button>
          <el-button
            type="danger"
            :disabled="selectedRows.length === 0"
            @click="handleBatchDelete"
          >
            <i class="el-icon-delete" /> 批量删除
          </el-button>
        </span>
      </div>

      <div v-loading="tableLoading" element-loading-text="加载中...">
        <el-table
          v-if="tableData.length > 0"
          :data="tableData"
          border
          @selection-change="handleSelectionChange"
        >
          <el-table-column type="selection" width="50" align="center" />
          <el-table-column type="index" label="序号" width="60" align="center" />
          <el-table-column prop="id" label="ID" width="80" />
          <el-table-column prop="title" label="名称" min-width="150" />
          <el-table-column prop="author" label="作者" width="100" />
          <el-table-column prop="cate_name" label="分类" width="120" />
          <el-table-column prop="status" label="状态" width="100">
            <template slot-scope="scope">
              <el-tag :type="getStatusType(scope.row.status)">
                {{ getStatusLabel(scope.row.status) }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="display_time" label="日期" width="120" />
          <el-table-column label="操作" fixed="right" width="180" align="center">
            <template slot-scope="scope">
              <el-button
                type="text"
                size="small"
                @click="handleEdit(scope.row)"
              >
                <i class="el-icon-edit" /> 编辑
              </el-button>
              <el-button
                type="text"
                size="small"
                :disabled="scope.row.status === '1'"
                @click="handleDelete(scope.row)"
              >
                <i class="el-icon-delete" /> 删除
              </el-button>
            </template>
          </el-table-column>
        </el-table>

        <div v-else class="empty-container">
          <div class="empty-content">
            <i class="el-icon-document" />
            <p class="empty-text">暂无数据</p>
            <p class="empty-tip">点击下方按钮添加第一条数据吧</p>
            <el-button type="primary" @click="handleAdd">
              <i class="el-icon-plus" /> 立即添加
            </el-button>
          </div>
        </div>
      </div>

      <pagination
        v-show="total > 0"
        :total="total"
        :page.sync="pagination.page"
        :limit.sync="pagination.limit"
        @pagination="getList"
      />
    </el-card>

    <el-dialog
      :title="dialogTitle"
      :visible.sync="dialogVisible"
      :close-on-click-modal="false"
      :before-close="handleDialogClose"
      width="600px"
    >
      <el-form
        ref="dataForm"
        :model="dataForm"
        :rules="dataRules"
        label-width="100px"
        :disabled="submitLoading"
      >
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="名称" prop="title">
              <el-input
                v-model="dataForm.title"
                placeholder="请输入名称"
                :disabled="submitLoading"
              />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="作者" prop="author">
              <el-input
                v-model="dataForm.author"
                placeholder="请输入作者"
                :disabled="submitLoading"
              />
            </el-form-item>
          </el-col>
        </el-row>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="分类" prop="cate_id">
              <el-select
                v-model="dataForm.cate_id"
                placeholder="请选择分类"
                :disabled="submitLoading"
                filterable
                clearable
                multiple
              >
                <el-option
                  v-for="item in cateOptions"
                  :key="item.value"
                  :label="item.label"
                  :value="item.value"
                />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="状态" prop="status">
              <el-select
                v-model="dataForm.status"
                placeholder="请选择状态"
                :disabled="submitLoading"
              >
                <el-option
                  v-for="item in statusOptions"
                  :key="item.value"
                  :label="item.label"
                  :value="item.value"
                />
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="日期" prop="display_time">
              <el-date-picker
                v-model="dataForm.display_time"
                type="date"
                placeholder="请选择日期"
                value-format="yyyy-MM-dd"
                :disabled="submitLoading"
                style="width: 100%"
              />
            </el-form-item>
          </el-col>
        </el-row>
        <el-row :gutter="20">
          <el-col :span="24">
            <el-form-item label="详情" prop="remark">
              <el-input
                v-model="dataForm.remark"
                type="textarea"
                :rows="4"
                placeholder="请输入详情"
                :disabled="submitLoading"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="handleDialogClose" :disabled="submitLoading">
          取 消
        </el-button>
        <el-button
          type="primary"
          :loading="submitLoading"
          @click="handleSubmit"
        >
          确 定
        </el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import Pagination from '@/components/Pagination'

export default {
  name: 'TableManage',
  components: { Pagination },
  data() {
    return {
      searchForm: {
        keyword: '',
        status: ''
      },
      statusOptions: [
        { label: '草稿', value: '0' },
        { label: '已发布', value: '1' },
        { label: '已下架', value: '2' }
      ],
      cateOptions: [],
      tableData: [],
      tableLoading: false,
      total: 0,
      pagination: {
        page: 1,
        limit: 10
      },
      selectedRows: [],
      dialogVisible: false,
      isEdit: false,
      currentId: null,
      submitLoading: false,
      dataForm: {
        title: '',
        author: '',
        cate_id: [],
        status: '0',
        display_time: '',
        remark: ''
      },
      dataRules: {
        title: [
          { required: true, message: '请输入名称', trigger: 'blur' },
          { min: 1, max: 100, message: '长度在 1 到 100 个字符', trigger: 'blur' }
        ],
        author: [
          { required: true, message: '请输入作者', trigger: 'blur' }
        ],
        cate_id: [
          { required: true, type: 'array', message: '请选择分类', trigger: 'change' }
        ],
        status: [
          { required: true, message: '请选择状态', trigger: 'change' }
        ]
      }
    }
  },
  computed: {
    dialogTitle() {
      return this.isEdit ? '编辑' : '新增'
    }
  },
  created() {
    this.getCateList()
    this.getList()
  },
  methods: {
    getStatusLabel(status) {
      const map = {
        '0': '草稿',
        '1': '已发布',
        '2': '已下架'
      }
      return map[status] || status
    },
    getStatusType(status) {
      const map = {
        '0': 'primary',
        '1': 'success',
        '2': 'warning'
      }
      return map[status] || ''
    },
    getCateList() {
      this.$http.get('/vue-admin-simple/cate/list', {
        params: { limit: 999 }
      }).then(res => {
        this.cateOptions = (res.data.records || [])
          .filter(o => o.enabled === '1')
          .map(o => ({
            value: o.id,
            label: o.name
          }))
      }).catch(err => {
        this.$message.error('获取分类列表失败')
      })
    },
    getList() {
      this.tableLoading = true
      const params = {
        page: this.pagination.page,
        limit: this.pagination.limit
      }
      if (this.searchForm.keyword) {
        params.keyword = this.searchForm.keyword
      }
      if (this.searchForm.status !== '') {
        params.status = this.searchForm.status
      }
      this.$http.get('/vue-admin-simple/article/list', { params })
        .then(res => {
          this.total = res.data.total || 0
          this.tableData = res.data.records || []
        })
        .catch(() => {
          this.$message.error('获取列表失败')
        })
        .finally(() => {
          this.tableLoading = false
        })
    },
    handleSearch() {
      this.pagination.page = 1
      this.getList()
    },
    handleReset() {
      this.searchForm = {
        keyword: '',
        status: ''
      }
      this.pagination = {
        page: 1,
        limit: 10
      }
      this.$refs.searchForm && this.$refs.searchForm.resetFields()
      this.getList()
    },
    handleSelectionChange(rows) {
      this.selectedRows = rows
    },
    handleAdd() {
      this.isEdit = false
      this.currentId = null
      this.submitLoading = false
      this.dialogVisible = true
      this.$nextTick(() => {
        this.$refs.dataForm && this.$refs.dataForm.resetFields()
      })
    },
    handleEdit(row) {
      this.isEdit = true
      this.currentId = row.id
      this.submitLoading = false
      this.dialogVisible = true
      this.$nextTick(() => {
        this.$refs.dataForm && this.$refs.dataForm.resetFields()
        this.$nextTick(() => {
          this.dataForm = {
            title: row.title || '',
            author: row.author || '',
            cate_id: Array.isArray(row.cate_id) ? row.cate_id : (row.cate_id ? [row.cate_id] : []),
            status: row.status || '0',
            display_time: row.display_time || '',
            remark: row.remark || ''
          }
        })
      })
    },
    handleDelete(row) {
      this.$confirm('此操作将永久删除该记录, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.$http.post('/vue-admin-simple/article/del', {
          id: [row.id]
        }).then(() => {
          this.$message.success('删除成功')
          this.getList()
        }).catch(() => {
          this.$message.error('删除失败')
        })
      }).catch(() => {})
    },
    handleBatchDelete() {
      if (this.selectedRows.length === 0) {
        this.$message.warning('请先选择要删除的记录')
        return
      }
      const hasPublished = this.selectedRows.some(row => row.status === '1')
      if (hasPublished) {
        this.$message.warning('已发布的记录无法删除')
        return
      }
      this.$confirm(`确定要删除选中的 ${this.selectedRows.length} 条记录吗?`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        const ids = this.selectedRows.map(row => row.id)
        this.$http.post('/vue-admin-simple/article/del', { id: ids })
          .then(() => {
            this.$message.success('删除成功')
            this.getList()
          })
          .catch(() => {
            this.$message.error('删除失败')
          })
      }).catch(() => {})
    },
    handleDialogClose() {
      if (this.submitLoading) return
      this.dialogVisible = false
    },
    handleSubmit() {
      this.$refs.dataForm.validate(valid => {
        if (valid) {
          this.submitLoading = true
          const submitData = { ...this.dataForm }
          if (this.isEdit) {
            submitData.id = this.currentId
          }
          this.$http.post('/vue-admin-simple/article/save', submitData)
            .then(() => {
              this.$message.success(this.isEdit ? '编辑成功' : '新增成功')
              this.dialogVisible = false
              this.getList()
            })
            .catch(err => {
              const msg = err.response?.data?.message || err.message || '操作失败'
              this.$message.error(msg)
            })
            .finally(() => {
              this.submitLoading = false
            })
        } else {
          console.log('表单验证失败')
          return false
        }
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.search-card {
  margin-bottom: 20px;

  ::v-deep .el-card__body {
    padding: 15px 20px;
  }
}

.table-card {
  ::v-deep .el-card__header {
    padding: 15px 20px;
  }

  ::v-deep .el-card__body {
    padding: 20px;
  }
}

.empty-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 300px;
}

.empty-content {
  text-align: center;
  color: #909399;

  i {
    font-size: 80px;
    color: #c0c4cc;
  }

  .empty-text {
    font-size: 18px;
    margin: 20px 0 10px;
  }

  .empty-tip {
    font-size: 14px;
    margin-bottom: 20px;
  }
}
</style>
