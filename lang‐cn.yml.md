prefix:
  command: '<grey>[<gradient:#C028FF:#5B00FF>Pl3xMap</gradient>]</grey> '
command:
  base: 查看地图 '<grey><click:open_url:'<web-address>'><web-address></click></grey>'
  event:
    click-for-help: 点击获取帮助
    click-to-confirm: 点击确认
    argument:
      optional-player: 如果未指定，则默认为执行命令的玩家（控制台必须指定玩家）
      optional-center: 如果未指定，则默认为（<white>0<gray>,</gray> 0</white>）
      optional-zoom: 地图缩放级别
      required-renderer: 必须指定渲染器
      required-world: 必须指定世界
  confirm:
    description: 确认待处理的命令
    not-rendering: <red>需要确认。请使用 <grey>/map confirm
    success: <red>您没有任何待确认的命令
  fullrender:
    description: 完整渲染一个世界
    starting: <green>开始完整渲染。查看更多信息，请使用 <grey>/map status</grey>
    no-region-files-found: <red>未找到 <world> 的区块文件。请使用 <u><click:open_url:'https://modrinth.com/plugin/chunky'>Chunky</click></u> 预生成您的世界，或等待加载的区块保存。
  help:
    description: 获取 Pl3xMap 命令的帮助
    argument:
      query: 帮助查询
  hide:
    description: 在地图上隐藏玩家
    already-hidden: <grey><player> <red>已经在地图上隐藏
    success: <grey><player> <green>现在在地图上隐藏
  pause:
    description: 暂停渲染器
    paused: <green>渲染器已暂停
    already-paused: <grey>渲染器已经暂停
  resume:
    description: 恢复渲染器
    resumed: <green>渲染器已恢复
    already-resumed: <grey>渲染器已经恢复
  radiusrender:
    description: 渲染世界的一部分
    starting: <green>开始半径渲染。查看更多信息，请使用 <grey>/map status</grey>
  reload:
    description: 重新加载插件
    success: <green>Pl3xMap <grey>v<version></grey> 已重新加载
  resetmap:
    description: 取消活动世界的渲染
    begin: <green>开始重置地图 <grey><world></grey>
    success: <green>成功重置地图 <grey><world>
    failed: <red>无法重置地图 <grey><world>
  show:
    description: 在地图上显示玩家
    not-hidden: <grey><player> <red>未在地图上隐藏
    success: <grey><player> <green>不再在地图上隐藏
  status:
    description: 查看渲染状态
  stitch:
    description: 将图块拼接成一张图像
    missing-directory: <red>无法找到图块目录。
    error-reading-directory: <red>读取图块目录时出现问题。
    empty-directory: <red>没有要拼接的图块。
    starting: |- 
      <green>开始拼接 <count> 张图块..
      <green><italic>（最小: <min-x>,<min-z> 最大: <max-x>,<max-z> 大小: <size-x>,<size-z>）
    finished: |- 
      <green>完成拼接 <count> 张图块！
      <green>您可以在 <grey>/tiles/<world>/stitched/<filename> 找到它
  version:
    description: 获取版本信息
    please-wait: <italic>正在检查版本，请稍候...
    still-checking: <italic>仍在检查...
    error:
      not-array: '<red>错误：响应不是一个数组'
      corrupt-json: '<red>错误：响应是损坏的 JSON'
      unknown-version: '<red>错误：响应中的版本未知'
      unable-to-determine: '<red>错误：无法确定最新版本'
    success: Pl3xMap v3 <version> (<italic><platform></italic>) git-<commit>
    snapshot: <yellow><italic>您正在运行快照版本
    latest-build-is: <yellow><italic>最新版本是 <build>
    running-latest-build: <green><italic>您正在运行最新版本。
    builds-behind: <yellow><italic>您落后于 <number> 个版本。
    download: '<yellow><italic>下载新版本：<gold><link>'
    time-traveler: <yellow><italic>您是时空旅行者吗？
httpd:
  started:
    success: <green>内部 Web 服务器正在运行于 <yellow><bind></yellow>:<yellow><port></yellow>
    error: <red>无法启动内部 Web 服务器
  stopped:
    success: <green>内部 Web 服务器已停止
    error: <red>内部 Web 服务器发生错误
  disabled: <green>内部 Web 服务器已禁用
progress:
  eta:
    unknown: 未知
error:
  must-specify-player: <red>必须指定玩家
  no-such-player: <red>没有找到玩家 <grey><player>
  must-specify-renderer: <red>必须指定渲染器
  no-such-renderer: <red>没有找到渲染器 <grey><renderer>
  must-specify-world: <red>必须指定世界
  no-such-world: <red>没有找到世界 <grey><world>
  world-disabled: <red>Pl3xMap 已禁用世界 <grey><world>
  not-valid-zoom-level: <red>不是有效的缩放级别
  point-invalid-format: '''<point>'' 不是有效的位置。所需格式为 ''<x> <z>'''
ui:
  layer:
    players: 玩家
    spawn: 生成点
    worldborder: 世界边界
  title: Pl3xMap
  block-and-biome-lang-file: zh_cn.json
  blockinfo:
    label: 方块信息
    value: <block><br /><biome>
    unknown:
      block: 未知方块
      biome: 未知生物群系
  coords:
    label: 坐标
    value: <x>, <y>, <z>
  link:
    label: 可分享的链接
    value: ''
  markers:
    label: 标记点
    value: 尚未配置标记点
  players:
    label: 玩家（<online>/<max>）
    value: 当前没有玩家在线
  worlds:
    label: 世界
    value: 尚未配置世界
  layers:
    label: 图层
    value: 尚未配置图层
