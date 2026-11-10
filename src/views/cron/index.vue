<template>
  <div class="page-shell cron-page">
    <div class="page-toolbar cron-page__toolbar">
      <template v-if="moduleOptions.length > 0">
        <span class="cron-page__module-label">模块</span>
        <el-button size="mini" @click="moduleFilter = moduleOptions.slice()">全选</el-button>
        <el-button size="mini" @click="moduleFilter = []">清空</el-button>
        <el-checkbox-group v-model="moduleFilter" size="mini" class="cron-page__module-group">
          <el-checkbox-button v-for="item in moduleOptions" :key="item" :label="item">{{ item }}</el-checkbox-button>
        </el-checkbox-group>
      </template>
      <div class="page-toolbar__group cron-page__toolbar-group">
        <el-select v-model="statusFilter" clearable placeholder="状态筛选" size="small" class="cron-page__status-filter">
          <el-option v-for="item in statusOptions" :key="item.value" :label="item.label" :value="item.value" />
        </el-select>
        <el-button size="small" @click="clearFilters">清空</el-button>
        <el-button size="small" type="primary" icon="el-icon-refresh" @click="refreshTasks">刷新列表</el-button>
        <el-button v-if="canManage" size="small" type="primary" plain icon="el-icon-plus" @click="cronAddTab">新增作业</el-button>
      </div>
      <el-input v-model="search" clearable placeholder="搜索函数名或任务名称" size="small" class="cron-page__search" />
    </div>

    <el-card class="panel-card cron-page__list-card">
      <div class="panel-header">
        <div class="panel-header__main">
          <div class="panel-title">作业列表</div>
          <div class="panel-subtitle">当前符合筛选条件 {{ filteredTaskData.length }} 个作业。</div>
        </div>
      </div>

      <el-table v-loading="loading" :data="filteredTaskData" border size="mini" class="cron-page__table" height="100%">

        <el-table-column label="函数名" prop="func" min-width="260" show-overflow-tooltip />
        <el-table-column label="任务名称" prop="name" min-width="220" show-overflow-tooltip />
        <el-table-column label="执行周期" prop="period" width="160">
          <template slot-scope="scope">{{ peroidFormat(null, null, scope.row.period) }}</template>
        </el-table-column>
        <el-table-column label="有效时间" min-width="260">
          <template slot-scope="scope">
            <div class="cron-page__time-range">
              <div>{{ new Date(scope.row.start).format("yyyy-MM-dd hh:mm:ss") }}</div>
              <div class="muted-text">至 {{ new Date(scope.row.end).format("yyyy-MM-dd hh:mm:ss") }}</div>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="当前状态" width="120">
          <template slot-scope="scope">
            <el-tag :type="statusTagType(scope.row)">{{ statusLabel(scope.row) }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="下次执行" width="160">
          <template slot-scope="scope">
            <div v-if="scope.row.status === 1 && scope.row.rid === null" class="cron-page__countdown">
              <span :style="{ color: '#16a34a', 'font-size': '14px' }">{{ getCountdown(scope.row) }}</span>
            </div>
            <span v-else-if="scope.row.rid !== null" class="cron-page__running-text"><i class="el-icon-loading"></i> 执行中</span>
            <span v-else class="muted-text">{{ scope.row.next || '-' }}</span>
          </template>
        </el-table-column>
        <el-table-column label="创建时间" prop="createtime" width="170" />
        <el-table-column label="更新时间" prop="updatetime" width="170" />
        <el-table-column label="操作" width="350" fixed="right">
          <template slot-scope="scope">
            <el-button v-if="canExecute && scope.row.rid" type="text" class="cron-page__live-btn" @click="openLiveLog(scope.row)">实时日志</el-button>
            <el-button type="text" @click="showTaskLog(scope.row)">执行历史</el-button>
            <el-button
              v-if="canExecute"
              :disabled="(scope.row.status !== 1 && scope.row.status !== 3) || scope.row.rid !== null"
              type="text"
              @click="manual(scope.row)"
            >
              手动执行
            </el-button>
            <el-button v-if="canManage" type="text" @click="showTaskRule(scope.row)">编辑</el-button>
            <el-button v-if="canManage && scope.row.status === 0" type="text" @click="cronSwitch(scope.row)">启动</el-button>
            <el-button v-if="canManage && scope.row.status !== 0" type="text" @click="cronSwitch(scope.row)">停止</el-button>
            <el-button v-if="canManage && scope.row.status === 0" type="text" @click="cronRemove(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <el-dialog
      :before-close="handlerClose"
      :close-on-click-modal="true"
      :close-on-press-escape="true"
      :visible.sync="taskLogShow"
      title="任务执行历史"
      width="42%"
      custom-class="compact-dialog"
    >

      <el-timeline v-infinite-scroll="load" class="list-scroll cron-page__timeline">
        <el-timeline-item
          v-for="(tasklog, index) in taskLogData"
          :key="index"
          :color="tasklog.code === -1 ? '#ef4444' : '#10b981'"
          :timestamp="tasklog.ts + ' 耗时：' + tasklog.costtime + '毫秒'"
          placement="top"
          size="large"
        >
          <el-card :body-style="{ padding: '0' }">
            <div slot="header" class="cron-page__timeline-header">
              <span :style="{ color: tasklog.code === -1 ? '#ef4444' : '#10b981' }">
                {{ tasklog.useragent === '' ? '自动触发' : ('手动触发(' + tasklog.useragent + ')') }}
              </span>
              <span class="cron-page__timeline-actions">
                <el-button type="text" @click="openLiveLogByMemo(tasklog)">日志</el-button>
                <el-button v-if="tasklog.code === 0" type="text" @click="taskLogDetail(tasklog.rid)">查看详情</el-button>
              </span>
            </div>
            <p class="cron-page__timeline-result" :style="{ color: tasklog.code === -1 ? '#ef4444' : '#10b981' }">
              执行结果：{{ tasklog.msg === '' ? 'SUCCESS' : tasklog.msg }}
            </p>
          </el-card>
        </el-timeline-item>
      </el-timeline>
    </el-dialog>

    <el-dialog
      :close-on-click-modal="false"
      :close-on-press-escape="false"
      :visible.sync="taskLogDetailShow"
      :fullscreen="true"
      title="任务执行详情"
      custom-class="compact-dialog"
    >

      <div class="split-panel cron-page__detail-layout">
        <el-card class="panel-card">
          <div class="panel-header">
            <div class="panel-header__main">
              <div class="panel-title">基础信息</div>
              <div class="panel-subtitle">查看本次任务执行节点、耗时和返回详情。</div>
            </div>
          </div>
          <el-descriptions :column="1" border>
            <el-descriptions-item label="RID">{{ taskLogDeailt.rid }}</el-descriptions-item>
            <el-descriptions-item label="应用标识">{{ taskLogDeailt.tapp }}</el-descriptions-item>
            <el-descriptions-item label="函数标识">{{ taskLogDeailt.func }}</el-descriptions-item>
            <el-descriptions-item label="开始时间">{{ taskLogDeailt.ts }}</el-descriptions-item>
            <el-descriptions-item label="任务耗时">
              {{ taskLogDeailt.costtime / 1000 < 10 ? (taskLogDeailt.costtime + '毫秒') : peroidFormat(0, 0, Math.floor(taskLogDeailt.costtime)) }}
            </el-descriptions-item>
            <el-descriptions-item label="执行节点">
              <el-tag size="small">{{ taskLogDeailt.tappip }}</el-tag>

            </el-descriptions-item>
          </el-descriptions>
        </el-card>
        <el-card class="panel-card">
          <div class="panel-header">
            <div class="panel-header__main">
              <div class="panel-title">执行日志</div>
              <div class="panel-subtitle">按时间顺序展示任务内部日志。</div>
            </div>
          </div>
          <div class="log-stream cron-page__detail-log">
            <div v-for="(item, index) in rpcLog" :key="index + '' + item.ts" class="log-stream__item">
              <span class="log-stream__meta">{{ item.ts }}</span>
              <span :style="{ color: levelColor[item.level] }">【{{ logLevel[item.level] }}】</span>
              <span style="color:#67e8f9">{{ item.clazz + '【' + item.method + ':' + item.line + '】 ' }}</span>
              <span>{{ item.content }}</span>
            </div>
          </div>
        </el-card>
      </div>
    </el-dialog>

    <el-drawer
      :visible.sync="liveLogShow"
      :with-header="false"
      :wrapper-closable="false"
      size="62%"
      custom-class="live-log-drawer"
      @close="closeLiveLog"
    >
      <div class="live-log">
        <div class="live-log__head">
          <div class="live-log__title-line">
            <span class="live-log__title">实时日志</span>
            <span class="live-log__func">{{ liveFunc }}</span>
            <span :class="['live-log__state', liveRunning ? 'is-running' : 'is-done']">
              <i :class="liveRunning ? 'el-icon-loading' : 'el-icon-circle-check'"></i>
              {{ liveRunning ? '执行中' : '已结束' }}
            </span>
            <i class="el-icon-close live-log__close" @click="liveLogShow = false"></i>
          </div>
          <div class="live-log__meta">
            <span class="live-log__rid">RID {{ liveRid }}</span>
            <span>起始 {{ liveStartText }}</span>
            <span>已接收 {{ liveLogs.length }} 行</span>
            <span>更新 {{ liveUpdatedText || '-' }}</span>
          </div>
        </div>

        <div class="live-log__toolbar">
          <el-switch v-model="liveAutoScroll" active-text="自动滚动" />
          <el-select v-model="liveLevel" size="mini" class="live-log__level-select">
            <el-option label="全部级别" :value="-1" />
            <el-option label="INFO 及以上" :value="2" />
            <el-option label="WARN 及以上" :value="3" />
            <el-option label="仅 ERROR" :value="4" />
          </el-select>
          <el-button size="mini" :icon="livePaused ? 'el-icon-video-play' : 'el-icon-video-pause'" @click="toggleLivePause">
            {{ livePaused ? '继续' : '暂停' }}
          </el-button>
          <el-button size="mini" icon="el-icon-refresh" @click="pollLiveLog(true)">刷新</el-button>
          <el-button size="mini" icon="el-icon-document-copy" @click="copyLiveLog">复制</el-button>
          <el-button size="mini" icon="el-icon-download" @click="downloadLiveLog">下载</el-button>
          <span :class="['live-log__hint', liveError ? 'is-error' : '']">
            {{ liveError || (livePaused ? '已暂停，点“继续”恢复' : (liveRunning ? '每 2 秒自动拉取' : '任务已结束，可手动刷新')) }}
          </span>
        </div>

        <div ref="liveLogBody" class="live-log__body" @scroll="onLiveScroll">
          <div v-if="liveFilteredLogs.length === 0" class="live-log__empty">
            {{ liveLoading ? '正在加载日志…' : '暂无日志输出（任务可能还没打印，或当前级别筛选下没有内容）' }}
          </div>
          <div v-for="item in liveFilteredLogs" :key="item.__key" :class="['live-log__line', 'is-lv' + item.level]">
            <span class="live-log__time">{{ item.ts }}</span>
            <span class="live-log__level" :style="{ color: liveLevelColor[item.level] || '#94a3b8' }">{{ liveLevelName[item.level] || item.level }}</span>
            <span class="live-log__where" :title="item.clazz + ':' + item.line">{{ shortClazz(item.clazz) }}:{{ item.line }}</span>
            <span class="live-log__content">{{ item.content }}</span>
          </div>
        </div>

        <div class="live-log__foot">
          <span>{{ liveRunning ? '随任务执行持续输出；单次最多保留最近 3000 行' : '本次执行已结束' }}</span>
          <span v-if="liveTruncated" class="live-log__warn">日志较多，已丢弃最早的部分</span>
        </div>
      </div>
    </el-drawer>

    <el-dialog :visible.sync="showCronDialog" :title="taskRuleAdd ? '新增作业' : '编辑作业'" width="82%" custom-class="compact-dialog">

      <div class="panel-stack">
        <div class="filter-grid">
          <div v-if="taskRuleAdd">
            <div class="section-caption">作业函数</div>
            <el-select v-model="cronChoose" placeholder="请选择作业函数" size="small" style="width: 100%">
              <el-option v-for="item in cronChooseOption" :key="item" :label="item" :value="item" />
            </el-select>
          </div>
          <div v-else>
            <div class="section-caption">作业函数</div>
            <el-input :value="cronFunc" disabled size="small" />
          </div>
          <div>
            <div class="section-caption">作业说明</div>
            <el-input v-model="cronName" size="small" />
          </div>
          <div>
            <div class="section-caption">执行周期（秒）</div>
            <el-input v-model="cronPeriod" size="small" @input="cronPeriod = cronPeriod.replace(/[^\d]/g, '')">
              <template slot="append">{{ cronPeriod ? peroidFormat(null, null, cronPeriod * 1000) : '未设置' }}</template>
            </el-input>
          </div>
          <div>
            <div class="section-caption">起止时间</div>
            <el-date-picker
              v-model="cronBetween"
              align="right"
              end-placeholder="结束时间"
              range-separator="至"
              size="small"
              start-placeholder="开始时间"
              style="width: 100%"
              type="datetimerange"
            />
          </div>
        </div>

        <div class="page-toolbar__group cron-page__shortcut-links">
          <el-link type="info" :underline="false" @click="cronPeriod = String((Number(cronPeriod) || 0) + 3600)">+1小时</el-link>
          <el-link type="info" :underline="false" @click="cronPeriod = String((Number(cronPeriod) || 0) + 86400)">+1天</el-link>
          <el-link type="info" :underline="false" @click="cronPeriod = String((Number(cronPeriod) || 0) + 604800)">+1周</el-link>
          <el-link type="info" :underline="false" @click="cronPeriod = String(Math.max(0, (Number(cronPeriod) || 0) - 3600))">-1小时</el-link>
          <el-link type="info" :underline="false" @click="cronPeriod = String(Math.max(0, (Number(cronPeriod) || 0) - 86400))">-1天</el-link>
          <el-link type="info" :underline="false" @click="cronPeriod = String(Math.max(0, (Number(cronPeriod) || 0) - 604800))">-1周</el-link>
          <el-button size="mini" type="info" plain @click="cronFuture">查看规则提示</el-button>
        </div>

        <div class="cron-page__rule-grid">
          <div class="cron-page__rule-card">
            <div class="panel-title">每日执行时段</div>
            <div class="panel-subtitle">执行：{{ taskRuleHour }}</div>
            <div class="panel-subtitle">跳过：{{ taskRuleHour2 }}</div>
            <el-select v-model="HH" multiple placeholder="请选择每日时段" style="width: 100%" @change="changeHH">
              <el-option v-for="item in options[1]" :key="item" :label="'每日 ' + item + '-' + (item + 1) + ' 点'" :value="item" />
            </el-select>
          </div>
          <div class="cron-page__rule-card">
            <div class="panel-title">每周执行日</div>
            <div class="panel-subtitle">执行：{{ taskRuleWeek }}</div>
            <div class="panel-subtitle">跳过：{{ taskRuleWeek2 }}</div>
            <el-select v-model="WW" multiple placeholder="请选择每周执行日" style="width: 100%" @change="changeWW">
              <el-option v-for="item in options[0]" :key="item" :label="WEEK[item]" :value="item" />
            </el-select>
          </div>
          <div class="cron-page__rule-card">
            <div class="panel-title">每月执行日</div>
            <div class="panel-subtitle">执行：{{ taskRuleMonth }}</div>
            <div class="panel-subtitle">跳过：{{ taskRuleMonth2 }}</div>
            <el-select v-model="MM" multiple placeholder="请选择每月执行日" style="width: 100%" @change="changeMM">
              <el-option v-for="item in options[2]" :key="item" :label="'每月 ' + item + ' 号'" :value="item" />
            </el-select>
          </div>
        </div>

        <div v-if="futureExecTimes.length > 0" class="cron-page__preview">
          <div class="panel-title">未来执行预览</div>
          <div class="panel-subtitle">根据当前规则和周期，接下来 5 次预计执行时间</div>
          <div class="cron-page__preview-list">
            <div v-for="(t, i) in futureExecTimes" :key="i" class="cron-page__preview-item">
              <el-tag size="small" type="info">{{ i + 1 }}</el-tag>
              <span>{{ t }}</span>
            </div>
          </div>
        </div>
      </div>
      <span slot="footer" class="dialog-footer">
        <el-button @click="taskRuleAdd = false; taskRule = false">取 消</el-button>
        <el-button type="primary" @click="cronAddOrEdit">保 存</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import request from "@/utils/request";
import 'vue-json-viewer/style.css';
import Cookies from "js-cookie";
import { Message } from "element-ui";

export default {
  name: "Task",
  data() {
    return {
      app: Cookies.get('app'),
      appInfo: JSON.parse(localStorage.getItem("app")) || {},
      loading: false,
      logLevel: ['TRACE', 'DEBUG', 'INFO', 'WARN', 'ERROR'],
      levelColor: ['#9E9E9E', '#8BC34A', '#409EFF', '#E6A23C', '#ff0000'],
      taskData: [],
      taskFunc: '',
      taskLogData: [],

      taskLogPageNo: 1,
      taskLogPageSize: 10,
      taskLogShow: false,
      taskLogDetailShow: false,
      taskLogDeailt: {},
      taskRuleHour: '',
      taskRuleHour2: '',
      taskRuleWeek: '',
      taskRuleWeek2: '',
      taskRuleMonth: '',
      taskRuleMonth2: '',
      WEEK: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'],
      options: [
        [0, 1, 2, 3, 4, 5, 6],
        [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23],
        [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31]
      ],
      WW: [0, 1, 2, 3, 4, 5, 6],
      HH: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23],
      MM: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31],
      taskRule: false,
      taskRuleAdd: false,
      cronChooseOption: [],
      cronChoose: '',
      rpcLog: [],
      // 实时日志抽屉
      liveLogShow: false,
      liveRid: '',
      liveFunc: '',
      liveLogs: [],
      liveCursor: '',
      liveRunning: false,
      livePaused: false,
      liveAutoScroll: true,
      liveLevel: -1,
      liveLoading: false,
      liveTruncated: false,
      liveUpdatedAt: '',
      liveStartText: '',
      liveEmptyRounds: 0,
      liveError: '',
      liveTimerId: null,
      livePolling: false,
      liveSeen: new Set(),
      liveLevelName: ['TRACE', 'DEBUG', 'INFO', 'WARN', 'ERROR'],
      liveLevelColor: ['#94a3b8', '#16a34a', '#2563eb', '#d97706', '#dc2626'],
      timerId: null,
      countdownTick: 0,
      countdownTimerId: null,
      search: '',
      statusFilter: '',
      moduleFilter: [],
      cronFunc: '',
      cronName: '',
      cronPeriod: '0',
      cronBetween: []
    };
  },
  computed: {
    canManage() {
      return this.appInfo.role === 1;
    },
    canExecute() {
      return this.appInfo.role === 1 || this.appInfo.role === 2;
    },
    roleLabel() {
      return this.appInfo.role === 1 ? '管理' : this.appInfo.role === 2 ? '协作' : '访客';
    },
    runningTaskCount() {
      return this.taskData.filter(item => item.rid !== null || item.status === 1).length;
    },
    pendingTaskCount() {
      return this.taskData.filter(item => item.status === 0).length;
    },
    skippedTaskCount() {
      return this.taskData.filter(item => item.status === 2 || item.status === 3).length;
    },
    statusOptions() {
      return [
        { label: '待生效', value: 0 },
        { label: '运行中', value: 1 },
        { label: '已跳过', value: 2 },
        { label: '已停止', value: 3 }
      ];
    },
    filteredTaskData() {
      const keyword = (this.search || '').trim().toLowerCase();
      return this.taskData.filter(item => {
        const matchKeyword = !keyword || item.func.toLowerCase().includes(keyword) || (item.name || '').toLowerCase().includes(keyword);
        const matchStatus = this.statusFilter === '' || item.status === this.statusFilter;
        const rowModule = (item.func || '').split('/')[1] || '';
        const matchModule = this.moduleFilter.includes(rowModule);
        return matchKeyword && matchStatus && matchModule;
      });
    },
    moduleOptions() {
      const modules = [...new Set(this.taskData.map(row => (row.func || '').split('/')[1]).filter(Boolean))];
      return modules.sort();
    },
    liveFilteredLogs() {
      if (this.liveLevel < 0) return this.liveLogs;
      return this.liveLogs.filter(item => item.level >= this.liveLevel);
    },
    futureExecTimes() {
      const period = Number(this.cronPeriod) * 1000;
      if (!period || period < 5000 || !this.cronBetween || !this.cronBetween[0] || !this.cronBetween[1]) return [];
      const startMs = this.cronBetween[0].getTime();
      const endMs = this.cronBetween[1].getTime();
      const now = Date.now();
      const results = [];
      // 对齐到周期：找到从start开始的下一个周期点
      let cursor = Math.max(startMs, now);
      if (cursor > startMs) {
        const steps = Math.ceil((cursor - startMs) / period);
        cursor = startMs + steps * period;
      }
      const maxTime = now + 400 * 86400000; // 搜索未来约13个月
      let guard = 0;
      while (cursor <= maxTime && results.length < 5 && guard < 500000) {
        guard++;
        if (cursor > now) {
          const d = new Date(cursor);
          const weekIdx = d.getDay() === 0 ? 6 : d.getDay() - 1;
          const hour = d.getHours();
          const date = d.getDate();
          const weekMatch = this.WW.includes(weekIdx);
          const hourMatch = this.HH.includes(hour);
          const monthMatch = this.MM.includes(date);
          if (weekMatch && hourMatch && monthMatch) {
            const label = d.format('yyyy-MM-dd hh:mm:ss');
            results.push(cursor > endMs ? label + '（已超出有效期）' : label);
            cursor += period;
          } else if (!hourMatch) {
            // 当前小时不匹配，跳到下一个匹配小时
            const nextH = this.HH.find(h => h > hour);
            const next = new Date(cursor);
            if (nextH !== undefined) {
              next.setHours(nextH, 0, 0, 0);
            } else {
              next.setDate(next.getDate() + 1);
              next.setHours(this.HH[0] || 0, 0, 0, 0);
            }
            cursor = startMs + Math.ceil((next.getTime() - startMs) / period) * period;
          } else {
            // 小时匹配但日/周不匹配，跳到明天首个匹配小时
            const next = new Date(cursor);
            next.setDate(next.getDate() + 1);
            next.setHours(this.HH[0] || 0, 0, 0, 0);
            cursor = startMs + Math.ceil((next.getTime() - startMs) / period) * period;
          }
        } else {
          cursor += period;
        }
      }
      return results;
    },
    showCronDialog: {
      get() {
        return this.taskRuleAdd || this.taskRule;
      },
      set(newVal) {
        if (!newVal) {
          this.taskRuleAdd = false;
          this.taskRule = false;
        }
      }
    }
  },
  mounted() {
    if (!this.app) {
      this.$router.push({ path: "/" });
      return;
    }
    this.getTaskList();
    this.timerId = setInterval(this.getTaskList, 3000);
    this.countdownTimerId = setInterval(() => { this.countdownTick++; }, 1000);
  },
  beforeDestroy() {
    if (this.timerId) {
      clearInterval(this.timerId);
    }
    if (this.countdownTimerId) {
      clearInterval(this.countdownTimerId);
    }
    this.stopLiveTimer();
  },
  methods: {
    getCountdown(row) {
      // eslint-disable-next-line no-unused-expressions
      this.countdownTick; // 触发响应式依赖，每秒刷新
      const ts = new Date(row.next).getTime();
      if (isNaN(ts)) return '-';
      let diff = Math.max(ts - Date.now(), 0);
      if (diff === 0) {
        row.rid = '';
        return '00:00:00';
      }
      const days = Math.floor(diff / 86400000);
      diff %= 86400000;
      const hours = Math.floor(diff / 3600000);
      diff %= 3600000;
      const minutes = Math.floor(diff / 60000);
      diff %= 60000;
      const seconds = Math.floor(diff / 1000);
      const pad = n => String(n).padStart(2, '0');
      return (days > 0 ? days + '天 ' : '') + pad(hours) + ':' + pad(minutes) + ':' + pad(seconds);
    },
    clearFilters() {
      this.search = '';
      this.statusFilter = '';
      this.moduleFilter = [];
    },
    refreshTasks() {
      this.getTaskList();
    },
    statusLabel(row) {
      if (row.rid !== null) return '执行中';
      if (row.status === 0) return '待生效';
      if (row.status === 1) return '运行中';
      if (row.status === 2) return '已跳过';
      return '已停止';
    },
    statusTagType(row) {
      if (row.rid !== null) return 'warning';
      if (row.status === 1) return 'success';
      if (row.status === 0) return 'info';
      if (row.status === 2) return '';
      return 'danger';
    },
    handlerClose() {
      this.taskLogPageNo = 1;
      this.taskLogData = [];
      this.taskLogShow = false;
    },
    manual(row) {
      this.$confirm('确认手动触发任务?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.loading = true;
        request({
          url: "/admin/cron/manual",
          params: {
            id: row.id
          }
        }).then(() => {
          row.rid = '';
          this.$message.success('任务已触发');
        }).finally(() => {
          this.loading = false;
        });
      }).catch(() => {
        this.$message.info('已取消');
      });
    },
    load() {
      this.taskLogPageNo++;
      this.taskLogList();
    },
    showTaskLog(row) {
      this.taskFunc = row.func;
      this.taskLogPageNo = 1;
      this.taskLogData = [];
      this.taskLogList();
      this.taskLogShow = true;
    },
    cronFuture() {
      this.$message.info('可通过“每日 / 每周 / 每月”三组规则组合出执行窗口。');
    },
    cronAddTab() {
      this.cronChoose = '';
      this.cronFunc = '';
      this.cronName = '';
      this.cronPeriod = '0';
      this.cronBetween = [];
      this.WW = [0, 1, 2, 3, 4, 5, 6];
      this.HH = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23];
      this.MM = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31];
      this.changeWW();
      this.changeHH();
      this.changeMM();
      request({
        url: "/admin/cron/cronAddOption",
        params: {}
      }).then((res) => {
        this.taskRuleAdd = true;
        this.cronChooseOption = res.data;
      });
    },
    cronAddOrEdit() {
      const currentFunc = this.taskRuleAdd ? this.cronChoose : this.cronFunc;
      if (!currentFunc || this.cronName == null || this.cronPeriod == null || Number(this.cronPeriod) > 31536000) {
        Message({ message: "参数错误", type: "error", duration: 2 * 1000 });
        return;
      }
      if (Number(this.cronPeriod) < 5) {
        Message({ message: "执行周期不能小于5秒", type: "error", duration: 2 * 1000 });
        return;
      }
      if (this.cronBetween == null || this.cronBetween[0] == null || this.cronBetween[1] == null) {
        Message({ message: "起止时间不能为空", type: "error", duration: 2 * 1000 });
        return;
      }
      this.loading = true;
      const params = {
        name: this.cronName,
        period: Number(this.cronPeriod),
        start: this.cronBetween[0].format("yyyy-MM-dd hh:mm:ss"),
        end: this.cronBetween[1].format("yyyy-MM-dd hh:mm:ss"),
        cron: this.options[0].map(x => this.WW.includes(x) ? 1 : 0).join('')
          + this.options[1].map(x => this.HH.includes(x) ? 1 : 0).join('')
          + this.options[2].map(x => this.MM.includes(x) ? 1 : 0).join('')
      };
      if (this.taskRuleAdd) params.func = this.cronChoose;
      else params.id = this.taskData.filter(x => x.func === this.cronFunc)[0].id;
      const url = this.taskRuleAdd ? "/admin/cron/cronAdd" : "/admin/cron/cronEdit";
      request({
        url: url,
        params: params
      }).then(() => {
        this.$message.success('操作成功');
        this.taskRuleAdd = false;
        this.taskRule = false;
        this.getTaskList();
      }).finally(() => {
        this.loading = false;
      });
    },
    changeWW() {
      const arr = this.WW.map(x => this.WEEK[x]);
      const arr2 = this.options[0].filter(x => !this.WW.includes(x)).map(x => this.WEEK[x]);
      this.taskRuleWeek = arr.length === 7 ? '全周' : arr.join('，');
      this.taskRuleWeek2 = arr2.length === 0 ? '无' : arr2.join('，');
    },
    changeHH() {
      const arr = this.HH.map(x => x + '点');
      const arr2 = this.options[1].filter(x => !this.HH.includes(x)).map(x => x + '点');
      this.taskRuleHour = arr.length === 24 ? '全天' : arr.join('，');
      this.taskRuleHour2 = arr2.length === 0 ? '无' : arr2.join('，');
    },
    changeMM() {
      const arr = this.MM.map(x => x + '号');
      const arr2 = this.options[2].filter(x => !this.MM.includes(x)).map(x => x + '号');
      this.taskRuleMonth = arr.length === 31 ? '全月' : arr.join('，');
      this.taskRuleMonth2 = arr2.length === 0 ? '无' : arr2.join('，');
    },
    showTaskRule(row) {
      this.cronFunc = row.func;
      this.cronName = row.name;
      this.cronPeriod = String(row.period / 1000);
      this.cronBetween = [new Date(row.start), new Date(row.end)];
      const week = row.cron.substring(0, 7);
      this.WW = [];
      for (let i = 0; i < week.length; i++) {
        if (week.charAt(i) === '1') this.WW.push(i);
      }
      this.changeWW();
      const hour = row.cron.substring(7, 31);
      this.HH = [];
      for (let i = 0; i < hour.length; i++) {
        if (hour.charAt(i) === '1') this.HH.push(i);
      }
      this.changeHH();
      this.MM = [];
      const month = row.cron.substring(31, 62);
      for (let i = 0; i < month.length; i++) {
        if (month.charAt(i) === '1') this.MM.push(i + 1);
      }
      this.changeMM();
      this.taskRule = true;
    },
    taskLogList() {
      this.loading = true;
      request({
        url: "/admin/cron/taskLogList",
        params: {
          func: this.taskFunc,
          pageNo: this.taskLogPageNo,
          pageSize: this.taskLogPageSize
        }
      }).then((res) => {
        if (res.data.length > 0) {
          res.data.map(item => this.taskLogData.push(item));
        }
      }).finally(() => {
        this.loading = false;
      });
    },
    taskLogDetail(rid) {
      this.loading = true;
      request({
        url: "/admin/rpclog/getCache",
        params: { rid: rid }
      }).then((res) => {
        this.taskLogDeailt = res.data;
        request({
          url: "/admin/rpclog/getRpcLog",
          params: { rid: rid }
        }).then(res2 => {
          this.rpcLog = res2.data;
          this.taskLogDetailShow = true;
        }).finally(() => {
          this.loading = false;
        });
      });
    },
    peroidFormat(row, column, value) {
      const p = value / 1000;
      if (p < 60) {
        return p + '秒';
      } else if (p < 3600) {
        const m = p % 60;
        return Math.floor(p / 60) + '分钟' + (m !== 0 ? (m + '秒') : '');
      } else if (p < 86400) {
        const q = p % 3600;
        const m = q % 60;
        return Math.floor(p / 3600) + '时' + (q !== 0 ? (Math.floor(q / 60) + '分' + (m !== 0 ? (m + '秒') : '')) : '');
      }
      const d = p % 86400;
      const q = d % 3600;
      const m = q % 60;
      return Math.floor(p / 86400) + '天' + (d !== 0 ? Math.floor(d / 3600) + '时' + (q !== 0 ? (Math.floor(q / 60) + '分' + (m !== 0 ? (m + '秒') : '')) : '') : '');
    },
    getTaskList() {
      request({
        url: "/admin/cron/tasklist",
        params: {}
      }).then((res) => {
        this.taskData = res.data;
        if (this.moduleFilter.length === 0) {
          this.moduleFilter = this.moduleOptions;
        }
      });
    },
    cronRemove(target) {
      this.$confirm('删除作业 ' + target.func, '确认执行此操作?', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        closeOnClickModal: false,
        closeOnPressEscape: false,
        type: 'danger',
        beforeClose: (action, instance, done) => {
          if (action === 'confirm') {
            instance.confirmButtonLoading = true;
            instance.confirmButtonText = '删除中...';
            this.loading = true;
            request({
              url: "/admin/cron/cronRemove",
              params: {
                id: target.id
              }
            }).then((res) => {
              this.loading = false;
              if (res.code === 0) {
                const checkInterval = setInterval(() => {
                  const check = this.taskData.filter(x => x.id === target.id);
                  if (check.length === 0) {
                    done();
                    instance.confirmButtonLoading = false;
                    clearInterval(checkInterval);
                  }
                }, 500);
              } else {
                done();
              }
            });
          } else {
            done();
          }
        }
      }).then(() => {
        this.$message.success('操作成功');
      }).catch(() => {
        this.$message.info('已取消');
      });
    },
    cronSwitch(target) {
      this.$confirm((target.status === 0 ? '启动作业 ' : '停止作业 ') + target.func, '确认执行此操作?', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        closeOnClickModal: false,
        closeOnPressEscape: false,
        type: 'warning',
        beforeClose: (action, instance, done) => {
          if (action === 'confirm') {
            instance.confirmButtonLoading = true;
            instance.confirmButtonText = '执行中...';
            this.loading = true;
            request({
              url: "/admin/cron/cronSwitch",
              params: {
                id: target.id
              }
            }).then((res) => {
              this.loading = false;
              if (res.code === 0) {
                const checkInterval = setInterval(() => {
                  const check = this.taskData.filter(x => x.id === target.id)[0].status;
                  if ((target.status !== 0 && check === 0) || (target.status === 0 && check !== 0)) {
                    done();
                    instance.confirmButtonLoading = false;
                    clearInterval(checkInterval);
                  }
                }, 500);
              } else {
                done();
              }
            });
          } else {
            done();
          }
        }
      }).then(() => {
        this.$message.success('操作成功');
      }).catch(() => {
        this.$message.info('已取消');
      });
    },
    // ===== 实时日志 =====
    fmtTs(ms) {
      const d = new Date(ms);
      const p = (n, w) => String(n).padStart(w || 2, '0');
      return d.getFullYear() + '-' + p(d.getMonth() + 1) + '-' + p(d.getDate()) + ' ' +
        p(d.getHours()) + ':' + p(d.getMinutes()) + ':' + p(d.getSeconds()) + '.' + p(d.getMilliseconds(), 3);
    },
    shortClazz(clazz) {
      if (!clazz) return '-';
      const arr = String(clazz).split('.');
      return arr[arr.length - 1];
    },
    openLiveLog(row) {
      // 运行中的作业：crontime 是本次执行开始时间，往前 2 秒兜住启动阶段的日志
      const since = row.crontime && row.crontime > 0
        ? this.fmtTs(row.crontime - 2000)
        : this.fmtTs(Date.now() - 3600 * 1000);
      this.startLiveLog(row.rid, row.func, since);
    },
    openLiveLogByMemo(memo) {
      // 执行历史进入：memo.ts 是该次执行的开始时间，且该次执行已结束
      const since = memo && memo.ts ? memo.ts : this.fmtTs(Date.now() - 3600 * 1000);
      this.startLiveLog(memo.rid, memo.func, since);
      this.liveRunning = false;
    },
    startLiveLog(rid, func, since) {
      this.stopLiveTimer();
      this.liveSeen = new Set();
      this.liveRid = rid || '';
      this.liveFunc = func || '';
      this.liveLogs = [];
      this.liveCursor = since;
      this.liveStartText = (since || '').slice(11, 23) || '-';
      this.liveRunning = true;
      this.livePaused = false;
      this.liveLevel = -1;
      this.liveAutoScroll = true;
      this.liveUpdatedAt = '';
      this.liveEmptyRounds = 0;
      this.liveError = '';
      this.liveTruncated = false;
      this.liveLogShow = true;
      this.$nextTick(() => {
        this.pollLiveLog(true);
        this.startLiveTimer();
      });
    },
    startLiveTimer() {
      this.stopLiveTimer();
      this.liveTimerId = setInterval(() => this.pollLiveLog(false), 2000);
    },
    stopLiveTimer() {
      if (this.liveTimerId) {
        clearInterval(this.liveTimerId);
        this.liveTimerId = null;
      }
    },
    closeLiveLog() {
      this.stopLiveTimer();
      this.liveLogShow = false;
    },
    toggleLivePause() {
      this.livePaused = !this.livePaused;
    },
    pollLiveLog(force) {
      if (!this.liveLogShow || !this.liveRid || this.livePolling) return;
      if (this.livePaused && !force) return;
      // 页面切到后台时不再拉取，避免无意义的 CK 查询
      if (document.hidden && !force) return;
      this.livePolling = true;
      this.liveLoading = true;
      request({
        url: "/admin/cron/taskLogTail",
        params: {
          rid: this.liveRid,
          since: this.liveCursor,
          limit: 200
        }
      }).then((res) => {
        const data = res.data || {};
        const logs = data.logs || [];
        this.liveRunning = !!data.running;
        this.liveError = '';
        if (data.cursor) {
          this.liveCursor = data.cursor;
        }
        let added = 0;
        if (logs.length > 0) {
          added = this.appendLiveLogs(logs);
          this.liveEmptyRounds = 0;
        } else {
          this.liveEmptyRounds++;
        }
        this.liveUpdatedAt = (data.serverTime || '').slice(11, 19);
        // 任务结束且连续 3 次没有新日志，停止轮询，避免空转
        if (!this.liveRunning && this.liveEmptyRounds >= 3) {
          this.stopLiveTimer();
        }
        // 单批已满说明还有积压，立即补拉一次；本批没有新增则不再重试，避免同一时间戳的数据导致死循环
        if (data.more && added > 0) {
          setTimeout(() => this.pollLiveLog(true), 200);
        }
      }).catch(() => {
        // 失败多为会话失效或链路异常，继续每 2 秒重试只会刷屏，停下来让用户手动刷新
        this.stopLiveTimer();
        this.liveError = '日志拉取失败，请点“刷新”重试';
      }).finally(() => {
        this.livePolling = false;
        this.liveLoading = false;
      });
    },
    appendLiveLogs(logs) {
      const added = [];
      logs.forEach((item) => {
        // 增量拉取用 ts >= since，边界会重复，这里按内容去重
        const key = item.ts + '|' + item.level + '|' + item.clazz + '|' + item.method + '|' + item.line + '|' + item.content;
        if (this.liveSeen.has(key)) return;
        this.liveSeen.add(key);
        item.__key = key;
        added.push(item);
      });
      if (added.length === 0) return 0;
      const merged = this.liveLogs.concat(added);
      if (merged.length > 3000) {
        this.liveLogs = merged.slice(merged.length - 3000);
        this.liveTruncated = true;
      } else {
        this.liveLogs = merged;
      }
      // 去重集合只需覆盖展示窗口，长任务下定期重建，避免内存持续增长
      if (this.liveSeen.size > 6000) {
        this.liveSeen = new Set(this.liveLogs.map((item) => item.__key));
      }
      if (this.liveAutoScroll) {
        this.$nextTick(this.scrollLiveToBottom);
      }
      return added.length;
    },
    scrollLiveToBottom() {
      const el = this.$refs.liveLogBody;
      if (el) {
        el.scrollTop = el.scrollHeight;
      }
    },
    onLiveScroll() {
      const el = this.$refs.liveLogBody;
      if (!el) return;
      // 用户往上翻时自动关闭跟随，回到底部再打开
      this.liveAutoScroll = el.scrollHeight - el.scrollTop - el.clientHeight < 40;
    },
    liveLogText() {
      return this.liveFilteredLogs.map((item) =>
        item.ts + ' [' + (this.liveLevelName[item.level] || item.level) + '] ' +
        (item.clazz || '') + ':' + item.line + ' ' + item.content
      ).join('\n');
    },
    copyLiveLog() {
      const text = this.liveLogText();
      if (!text) {
        this.$message.info('暂无日志可复制');
        return;
      }
      const done = () => this.$message.success('已复制 ' + this.liveFilteredLogs.length + ' 行');
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(done).catch(() => this.fallbackCopy(text, done));
      } else {
        this.fallbackCopy(text, done);
      }
    },
    fallbackCopy(text, done) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        done();
      } catch (e) {
        this.$message.error('复制失败，请手动选择日志内容');
      }
      document.body.removeChild(ta);
    },
    downloadLiveLog() {
      const text = this.liveLogText();
      if (!text) {
        this.$message.info('暂无日志可下载');
        return;
      }
      const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = (this.liveFunc || 'cron').replace(/\//g, '_') + '_' + this.liveRid + '.log';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }
  }
};
</script>

<style lang="scss" scoped>
.cron-page {
  position: relative;
  height: calc(100vh - 66px);
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.cron-page__toolbar {
  position: sticky;
  top: 0;
  z-index: 20;
  flex: 0 0 auto;
  flex-wrap: wrap;
  justify-content: flex-start;
  padding: 10px 12px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.96);
  backdrop-filter: blur(8px);
  box-shadow: 0 8px 24px rgba(15, 23, 42, 0.08);
}


.cron-page__toolbar-group {
  flex-wrap: wrap;
}

.cron-page__summary-grid {
  margin-top: 14px;
}

.cron-page__search {
  width: 400px;
  min-width: 400px;
  flex: 0 0 auto;
  margin-left: auto;
}

.cron-page__status-filter {
  width: 140px;
  min-width: 140px;
}

.cron-page__module-label {
  flex: 0 0 auto;
  font-size: 13px;
  color: #64748b;
  margin-left: 4px;
}

.cron-page__module-group {
  flex: 0 0 auto;
}

.cron-page__list-card {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-height: 0;
}

::v-deep .cron-page__list-card .el-card__body {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-height: 0;
}

.cron-page__table {
  flex: 1;
  min-height: 0;
}

.cron-page__table-actions {

  max-width: 250px;
}

.cron-page__time-range {
  font-size: 12px;
  line-height: 1.45;
}


.cron-page__countdown {
  min-width: 90px;
}

.cron-page__preview {
  padding: 12px;
  border-radius: 12px;
  background: #f8fbff;
  border: 1px solid rgba(226, 232, 240, 0.9);
}

.cron-page__preview-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-top: 8px;
}

.cron-page__preview-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #334155;
}

.cron-page__running-text {
  color: #16a34a;
}

.cron-page__timeline {
  padding: 6px;
}

.cron-page__timeline-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.cron-page__timeline-result {
  padding: 0 8px 10px;
  font-size: 12px;
  line-height: 1.45;
}

.cron-page__detail-layout {
  grid-template-columns: minmax(300px, 30%) minmax(0, 1fr);
}

.cron-page__detail-log {
  min-height: calc(100vh - 180px);
  max-height: calc(100vh - 180px);
}

.cron-page__shortcut-links {
  row-gap: 4px;
}

.cron-page__rule-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.cron-page__rule-card {
  padding: 14px;
  border-radius: 16px;
  background: #f8fbff;
  border: 1px solid rgba(226, 232, 240, 0.9);
}


@media (max-width: 1200px) {
  .cron-page__rule-grid,
  .cron-page__detail-layout {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 992px) {
  .cron-page {
    height: auto;
    min-height: auto;
  }

  .cron-page__list-card {
    min-height: calc(100vh - 220px);
  }
}

/* ===== 实时日志抽屉（白底） ===== */
.cron-page__live-btn {
  color: #16a34a;
  font-weight: 600;
}

.cron-page__timeline-actions {
  display: inline-flex;
  align-items: center;
  gap: 12px;
}

::v-deep .live-log-drawer {
  background: #ffffff;

  .el-drawer__body {
    padding: 0;
    overflow: hidden;
  }
}

.live-log {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: #ffffff;
  color: #1e293b;
}

.live-log__head {
  flex: 0 0 auto;
  padding: 16px 20px 10px;
  border-bottom: 1px solid #e5e7eb;
  background: #ffffff;
}

.live-log__title-line {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.live-log__title {
  font-size: 15px;
  font-weight: 600;
  color: #0f172a;
  letter-spacing: 0.5px;
}

.live-log__func {
  padding: 2px 8px;
  border: 1px solid #dbeafe;
  border-radius: 6px;
  font-family: 'JetBrains Mono', Consolas, Monaco, monospace;
  font-size: 12.5px;
  color: #1d4ed8;
  background: #eff6ff;
}

.live-log__state {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 9px;
  border-radius: 999px;
  font-size: 12px;

  &.is-running {
    color: #15803d;
    background: #dcfce7;
  }

  &.is-done {
    color: #64748b;
    background: #f1f5f9;
  }
}

.live-log__close {
  margin-left: auto;
  font-size: 18px;
  color: #94a3b8;
  cursor: pointer;

  &:hover {
    color: #475569;
  }
}

.live-log__meta {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 8px;
  font-family: 'JetBrains Mono', Consolas, Monaco, monospace;
  font-size: 11.5px;
  color: #64748b;
}

.live-log__rid {
  color: #94a3b8;
}

.live-log__toolbar {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  padding: 10px 20px;
  border-bottom: 1px solid #e5e7eb;
  background: #f8fafc;

  ::v-deep .el-switch__label {
    color: #64748b;
  }

  ::v-deep .el-switch__label.is-active {
    color: #2563eb;
  }

  ::v-deep .el-button {
    background: #ffffff;
    border-color: #dcdfe6;
    color: #475569;

    &:hover {
      background: #f0f7ff;
      border-color: #bfdbfe;
      color: #2563eb;
    }
  }
}

.live-log__level-select {
  width: 128px;

  ::v-deep .el-input__inner {
    background: #ffffff;
    border-color: #dcdfe6;
    color: #334155;
  }
}

.live-log__hint {
  margin-left: auto;
  font-size: 11.5px;
  color: #94a3b8;

  &.is-error {
    color: #dc2626;
  }
}

.live-log__body {
  flex: 1 1 auto;
  overflow: auto;
  padding: 10px 0 20px;
  background: #ffffff;
  font-family: 'JetBrains Mono', Consolas, Monaco, monospace;
  font-size: 12.5px;
  line-height: 1.7;
}

.live-log__line {
  display: flex;
  gap: 10px;
  padding: 1px 18px;
  border-left: 2px solid transparent;

  &:hover {
    background: #f8fafc;
  }

  &.is-lv3 {
    border-left-color: #f59e0b;
    background: #fffbeb;
  }

  &.is-lv4 {
    border-left-color: #ef4444;
    background: #fef2f2;
  }
}

.live-log__time {
  flex: 0 0 auto;
  color: #94a3b8;
  white-space: nowrap;
}

.live-log__level {
  flex: 0 0 46px;
  font-weight: 600;
}

.live-log__where {
  flex: 0 0 auto;
  max-width: 190px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  color: #94a3b8;
}

.live-log__content {
  flex: 1 1 auto;
  white-space: pre-wrap;
  word-break: break-word;
  color: #1e293b;
}

.live-log__empty {
  padding: 56px 20px;
  text-align: center;
  color: #94a3b8;
  font-size: 13px;
}

.live-log__foot {
  flex: 0 0 auto;
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 8px 20px;
  border-top: 1px solid #e5e7eb;
  background: #f8fafc;
  font-size: 11.5px;
  color: #94a3b8;
}

.live-log__warn {
  color: #b45309;
}

</style>
