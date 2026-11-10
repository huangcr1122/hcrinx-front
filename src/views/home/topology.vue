<template>
  <div class="page-shell topology-page" v-loading="loading" element-loading-text="正在加载拓扑数据...">
    <div class="page-header">
      <div class="page-header__main">
        <div class="page-header__title">应用拓扑</div>
      </div>
      <div class="page-header__actions">
        <el-radio-group v-model="viewMode" size="small" @change="handleViewChange">
          <el-radio-button label="instance">实例视图</el-radio-button>
          <el-radio-button label="depend">依赖视图</el-radio-button>
        </el-radio-group>
        <el-select v-if="viewMode === 'depend'" v-model="depHours" size="small" style="width: 132px" @change="fetchDeps">
          <el-option :value="1" label="最近 1 小时" />
          <el-option :value="24" label="最近 24 小时" />
          <el-option :value="168" label="最近 7 天" />
        </el-select>
        <span class="page-header__hint">{{ lastUpdatedText }}</span>
        <el-button size="small" type="primary" icon="el-icon-refresh-right" @click="refreshCurrent">刷新</el-button>
      </div>
    </div>

    <div v-if="viewMode === 'instance'" class="summary-row">
      <div v-for="item in summaryCards" :key="item.label" class="summary-item">
        <div class="summary-item__value">{{ item.value }}</div>
        <div class="summary-item__label">{{ item.label }}</div>
        <div class="summary-item__meta">{{ item.meta }}</div>
      </div>
    </div>

    <el-card shadow="never" class="panel-card topology-card">
      <div v-if="viewMode === 'instance'">
        <div class="panel-header">
          <div class="panel-header__main">
            <div class="panel-title">实例关系图</div>
            <div class="panel-subtitle">节点标签展示应用、实例地址与进程号，悬浮可查看 CPU、物理内存、最大堆、启动时间与认证状态。</div>
          </div>
          <span class="status-pill">{{ hasTopology ? `已加载 ${data.length} 个节点` : '暂无拓扑数据' }}</span>
        </div>

        <div v-if="hasTopology" ref="topologyChart" class="topology-chart"></div>
        <div v-else class="page-empty page-empty--soft topology-page__empty">
          <div class="page-empty__title">暂无可展示的拓扑实例</div>
          <div class="page-empty__desc">当前未获取到应用实例或连接关系，请确认服务已启动后重新刷新拓扑视图。</div>
          <div class="page-empty__actions">
            <el-button size="small" type="primary" plain @click="fetchTopology">重新加载</el-button>
          </div>
        </div>

        <div v-if="hasTopology" class="legend-row">
          <span v-for="item in legendItems" :key="item.label" class="legend-item">
            <i :style="{ background: item.color }"></i>{{ item.label }}
          </span>
          <span class="legend-hint">节点大小按实例规格固定，位置可拖拽，滚轮缩放</span>
        </div>
      </div>

      <div v-else>
        <div class="panel-header">
          <div class="panel-header__main">
            <div class="panel-title">应用依赖图</div>
            <div class="panel-subtitle">按 rpc_memo 聚合调用关系：箭头方向为调用方 → 被调方，线宽表示调用量，颜色表示错误率（绿 &lt;1%、橙 1%~5%、红 &gt;5%）。</div>
          </div>
          <span class="status-pill">{{ hasDep ? `${depNodes.length} 个应用 · ${depLinks.length} 条依赖` : '暂无依赖数据' }}</span>
        </div>

        <div v-if="hasDep" ref="depChart" class="topology-chart"></div>
        <div v-else class="page-empty page-empty--soft topology-page__empty">
          <div class="page-empty__title">当前时间窗内没有调用关系</div>
          <div class="page-empty__desc">换一个时间范围，或确认应用已产生跨应用调用后重试。</div>
        </div>

        <div v-if="hasDep" class="legend-row">
          <span class="legend-item"><i style="background: rgba(100,116,139,.65)"></i>正常</span>
          <span class="legend-item"><i style="background: #e6a23c"></i>错误率 1%~5%</span>
          <span class="legend-item"><i style="background: #f56c6c"></i>错误率 &gt;5%</span>
          <span class="legend-hint">线宽按调用量对数缩放，悬浮查看调用量、错误数与平均耗时</span>
        </div>
      </div>
    </el-card>
  </div>
</template>

<script>
import * as echarts from 'echarts';
import request from "@/utils/request";

export default {
  name: 'DraggableTopology',
  data() {
    return {
      chartInstance: null,
      depChartInstance: null,
      loading: false,
      lastUpdatedAt: '',
      viewMode: 'instance',
      depHours: 24,
      data: [],
      links: [],
      depNodes: [],
      depLinks: [],
      pollTimer: null,
    };
  },
  computed: {
    hasTopology() {
      return this.data.length > 0;
    },
    hasDep() {
      return this.depNodes.length > 0;
    },
    uniqueAppCount() {
      return new Set(this.data.map(item => item.app)).size;
    },
    serviceNodeCount() {
      return this.data.filter(item => item.app !== 'router' && item.app !== 'admin').length;
    },
    lastUpdatedText() {
      return this.lastUpdatedAt ? `最近同步 ${this.lastUpdatedAt}` : '支持拖拽节点查看实例关系';
    },
    summaryCards() {
      return [
        { label: '拓扑节点', value: this.data.length, meta: '包含网关、管理端与业务实例' },
        { label: '连接关系', value: this.links.length, meta: '按实例上下游关系绘制箭头连接' },
        { label: '应用数量', value: this.uniqueAppCount, meta: '按 APP 名称聚合计算' },
        { label: '业务实例', value: this.serviceNodeCount, meta: '已剔除 router 与 admin 基础节点' },
      ];
    },
    legendItems() {
      return [
        { label: 'Router 网关', color: '#e2e8f0' },
        { label: 'Admin 管理端', color: '#c7d2fe' },
        { label: '业务服务实例', color: '#7f9cf5' },
      ];
    },
  },
  mounted() {
    this.fetchTopology();
    window.addEventListener('resize', this.handleResize);
    this.pollTimer = setInterval(() => {
      if (document.visibilityState === 'visible') this.refreshCurrent();
    }, 30000);
  },
  beforeDestroy() {
    clearInterval(this.pollTimer);
    window.removeEventListener('resize', this.handleResize);
    if (this.chartInstance) {
      this.chartInstance.dispose();
    }
    if (this.depChartInstance) {
      this.depChartInstance.dispose();
    }
  },
  methods: {
    handleResize() {
      if (this.chartInstance) {
        this.chartInstance.resize();
      }
      if (this.depChartInstance) {
        this.depChartInstance.resize();
      }
    },
    refreshCurrent() {
      if (this.viewMode === 'instance') {
        this.fetchTopology();
      } else {
        this.fetchDeps();
      }
    },
    handleViewChange(mode) {
      if (mode === 'instance') {
        if (this.depChartInstance) {
          this.depChartInstance.dispose();
          this.depChartInstance = null;
        }
        this.$nextTick(() => {
          if (this.hasTopology) this.initChart();
        });
      } else {
        if (this.chartInstance) {
          this.chartInstance.dispose();
          this.chartInstance = null;
        }
        this.fetchDeps();
      }
    },
    colorOf(app) {
      const palette = ['#7f9cf5', '#6ec6a8', '#f0a97a', '#b8a1e3', '#8ec5d6', '#e6b89c', '#9dc08b', '#c9a7d8', '#84a9c0', '#d9a5a5'];
      let hash = 0;
      for (let i = 0; i < app.length; i += 1) {
        hash = (hash * 31 + app.charCodeAt(i)) >>> 0;
      }
      return palette[hash % palette.length];
    },
    formatDuration(millis) {
      if (!millis || millis < 0) return '--';
      const days = Math.floor(millis / 86400000);
      const hours = Math.floor((millis % 86400000) / 3600000);
      const minutes = Math.floor((millis % 3600000) / 60000);
      if (days > 0) return `${days} 天 ${hours} 小时`;
      if (hours > 0) return `${hours} 小时 ${minutes} 分`;
      return `${minutes} 分钟`;
    },
    formatDateTime(value) {
      const date = value instanceof Date ? value : new Date(value);
      if (Number.isNaN(date.getTime())) return '--';
      if (typeof date.format === 'function') {
        return date.format('yyyy-MM-dd hh:mm:ss');
      }
      const pad = (num) => String(num).padStart(2, '0');
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())} ${pad(date.getHours())}:${pad(date.getMinutes())}:${pad(date.getSeconds())}`;
    },
    formatNumberToGB(value) {
      const number = Number(value);
      if (Number.isNaN(number) || !number) return '0.0';
      return (number / 1024 / 1024 / 1024).toFixed(1);
    },
    fetchTopology() {
      this.loading = true;
      request({
        url: "/admin/home/getTopology",
        params: {},
      }).then((res) => {
        const nodeList = (res.data && res.data.data) || [];
        const linkList = (res.data && res.data.links) || [];
        this.data = nodeList.map((item) => {
          const node = {...item};
          node.id = `${node.app}.${node.appip}.${node.processid}`;
          node.uptimeRaw = node.uptime;
          node.uptime = this.formatDateTime(node.uptime);
          node.memory = this.formatNumberToGB(node.memory);
          node.heap = this.formatNumberToGB(node.heap);
          node.symbolSize = 77;
          if (node.app === 'router') {
            node.itemStyle = {color: '#e2e8f0'};
            node.connecttime = '--';
            node.symbolSize = 84;
          } else if (node.app === 'admin') {
            node.itemStyle = {color: '#c7d2fe'};
            node.connecttime = this.formatDateTime(node.connecttime);
            node.symbolSize = 80;
          } else {
            node.itemStyle = {color: this.colorOf(node.app)};
            node.connecttime = this.formatDateTime(node.connecttime);
          }
          return node;
        });
        this.links = linkList.map(item => ({
          source: item.split('->')[0],
          target: item.split('->')[1],
        }));
        this.lastUpdatedAt = this.formatDateTime(new Date());
      }).catch(() => {
        this.data = [];
        this.links = [];
        this.$message.error('拓扑数据加载失败');
      }).finally(() => {
        this.loading = false;
        this.$nextTick(() => {
          if (this.hasTopology) {
            this.initChart();
          } else if (this.chartInstance) {
            this.chartInstance.clear();
          }
        });
      });
    },
    fetchDeps() {
      this.loading = true;
      request({
        url: "/admin/home/getTopologyDeps",
        params: {hours: this.depHours},
      }).then((res) => {
        const rows = res.data || [];
        const nameOf = (app) => (app === 'router' ? '网关' : app === 'cron' ? '定时作业' : app);
        const nodeMap = {};
        const linkMap = {};
        rows.forEach((row) => {
          const source = nameOf(row.fapp);
          const target = nameOf(row.tapp);
          if (!source || !target || source === target) return;
          const cnt = Number(row.cnt) || 0;
          nodeMap[source] = (nodeMap[source] || 0) + cnt;
          nodeMap[target] = (nodeMap[target] || 0) + cnt;
          const key = `${source}->${target}`;
          if (!linkMap[key]) linkMap[key] = {source, target, cnt: 0, err: 0, costSum: 0};
          linkMap[key].cnt += cnt;
          linkMap[key].err += Number(row.err) || 0;
          linkMap[key].costSum += (Number(row.avgcost) || 0) * cnt;
        });
        this.depNodes = Object.keys(nodeMap).map((name) => ({
          name,
          value: nodeMap[name],
          symbolSize: Math.min(64, 26 + Math.log10(nodeMap[name] + 1) * 12),
          category: name === '网关' ? 0 : name === '定时作业' ? 1 : 2,
          itemStyle: {color: name === '网关' ? '#e2e8f0' : name === '定时作业' ? '#f3d19e' : name === 'admin' ? '#c7d2fe' : this.colorOf(name)},
        }));
        this.depLinks = Object.values(linkMap).map((link) => {
          const rate = link.cnt ? link.err / link.cnt : 0;
          return {
            source: link.source,
            target: link.target,
            value: link.cnt,
            cnt: link.cnt,
            err: link.err,
            rate,
            avgcost: link.cnt ? Math.round(link.costSum / link.cnt) : 0,
            lineStyle: {
              width: Math.min(6, 1 + Math.log10(link.cnt + 1) * 1.6),
              color: rate > 0.05 ? '#f56c6c' : rate > 0.01 ? '#e6a23c' : 'rgba(100,116,139,.65)',
              curveness: 0.12,
            },
          };
        });
        this.lastUpdatedAt = this.formatDateTime(new Date());
      }).catch(() => {
        this.depNodes = [];
        this.depLinks = [];
        this.$message.error('依赖数据加载失败');
      }).finally(() => {
        this.loading = false;
        this.$nextTick(() => {
          if (this.hasDep) this.initDepChart();
        });
      });
    },
    initDepChart() {
      if (!this.$refs.depChart) return;
      if (!this.depChartInstance) {
        this.depChartInstance = echarts.init(this.$refs.depChart);
      }
      this.depChartInstance.setOption({
        tooltip: {
          trigger: 'item',
          backgroundColor: 'rgba(15, 23, 42, 0.92)',
          borderColor: 'rgba(148, 163, 184, 0.4)',
          borderWidth: 1,
          textStyle: {color: '#fff', fontSize: 12, lineHeight: 18},
          formatter: (params) => {
            if (params.dataType === 'edge') {
              const link = params.data;
              return `<div>
                <p>${link.source} → ${link.target}</p>
                <p>调用量：${link.cnt}</p>
                <p>错误数：${link.err}（${(link.rate * 100).toFixed(2)}%）</p>
                <p>平均耗时：${link.avgcost} ms</p>
              </div>`;
            }
            const node = params.data || {};
            return `<div><p>应用：${node.name}</p><p>关联调用量：${node.value}</p></div>`;
          },
        },
        series: [{
          type: 'graph',
          layout: 'force',
          force: {
            repulsion: 600,
            edgeLength: [160, 240],
            gravity: 0.15,
            preventOverlap: true,
            nodeSize: 56,
            layoutAnimation: true,
            coolingTime: 1500,
          },
          draggable: true,
          roam: true,
          edgeSymbol: ['none', 'arrow'],
          edgeSymbolSize: 10,
          data: this.depNodes,
          links: this.depLinks,
          categories: [{name: '网关'}, {name: '定时作业'}, {name: '应用'}],
          label: {show: true, position: 'right', distance: 6, fontSize: 12, color: '#0f172a', textBorderColor: '#fff', textBorderWidth: 2},
          emphasis: {focus: 'adjacency', lineStyle: {width: 5}},
          lineStyle: {curveness: 0.12},
        }],
      }, true);
      this.handleResize();
    },
    initChart() {
      if (!this.$refs.topologyChart) return;
      if (!this.chartInstance) {
        this.chartInstance = echarts.init(this.$refs.topologyChart);
      }
      const chartOption = {
        tooltip: {
          trigger: 'item',
          backgroundColor: 'rgba(15, 23, 42, 0.92)',
          borderColor: 'rgba(148, 163, 184, 0.4)',
          borderWidth: 1,
          textStyle: {color: '#fff', fontSize: 12, lineHeight: 16},
          formatter: (params) => {
            const nodeData = params.data || {};
            if (params.dataType === 'node') {
              return `<div class="custom-tooltip">
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">APP</span>: ${nodeData.app || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">名称</span>: ${nodeData.name || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">IP地址</span>: ${nodeData.appip || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">进程号</span>: ${nodeData.processid || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">启动</span>: ${nodeData.uptime || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">在线</span>: ${nodeData.uptimeRaw ? this.formatDuration(Date.now() - nodeData.uptimeRaw) : '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">认证</span>: ${nodeData.connecttime || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">CPU</span>: ${nodeData.cpuInfo || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">核心</span>: ${nodeData.cpuCore || '--'} Core</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">物理内存</span>: ${nodeData.memory || '--'} GB</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">最大堆</span>: ${nodeData.heap || '--'} GB</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">系统</span>: ${nodeData.os || '--'}</p>
                <p><span style="color: #67e8f9;width: 46px; display: inline-block;">JVM</span>: ${nodeData.jvm || '--'}</p>
              </div>`;
            }
            return '';
          },
        },
        series: [{
          type: 'graph',
          layout: 'force',
          force: {
            preventOverlap: true,
            nodeSize: 77,
            repulsion: 666,
            gravity: 0.01,
            edgeLength: 300,
            friction: 0.7,
            layoutAnimation: true,
            coolingTime: 2000,
          },
          draggable: true,
          roam: true,
          edgeSymbol: ['none', 'arrow'],
          edgeSymbolSize: 10,
          lineStyle: {color: 'rgba(100, 116, 139, 0.55)', width: 2, curveness: 0.2},
          data: this.data,
          links: this.links,
          label: {
            show: true,
            formatter: (params) => `${params.data.app}\n${params.data.appip}\n${params.data.processid}`,
            color: '#0f172a',
          },
          emphasis: {focus: 'adjacency'}
        }]
      };
      this.chartInstance.setOption(chartOption, true);
      this.setupChartEvents();
      this.handleResize();
    },
    setupChartEvents() {
      if (!this.chartInstance) return;
      this.chartInstance.off('mouseup');
      this.chartInstance.getZr().off('click');
      this.chartInstance.on('mouseup', () => {});
      this.chartInstance.getZr().on('click', (params) => {
        if (!params.target) {
          this.chartInstance.dispatchAction({type: 'downplay'});
        }
      });
    }
  }
};
</script>

<style lang="scss" scoped>
.summary-row {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin-bottom: 14px;
}

.summary-item {
  padding: 12px 16px;
  background: #fff;
  border: 1px solid #e3e6eb;
  border-radius: 8px;
}

.summary-item__value {
  font-size: 22px;
  font-weight: 600;
  line-height: 1.2;
  color: #2c3e50;
}

.summary-item__label {
  margin-top: 4px;
  font-size: 12px;
  color: #7f8c9b;
}

.summary-item__meta {
  margin-top: 2px;
  font-size: 11px;
  color: #b0b8c4;
}

.legend-row {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 10px 4px 0;
  font-size: 12px;
  color: #606266;
}

.legend-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;

  i {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 2px;
  }
}

.legend-hint {
  margin-left: auto;
  color: #b0b8c4;
}

.topology-card {
  padding: 0;
}

.topology-page__empty {
  min-height: 540px;
}

.topology-chart {
  height: calc(100vh - 360px);
  min-height: 480px;
  border-radius: 16px;
  background: linear-gradient(180deg, #f8fbff, #edf5ff);
}

::v-deep .topology-card .el-card__body {
  padding: 16px;
}

@media (max-width: 900px) {
  .summary-row {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>

