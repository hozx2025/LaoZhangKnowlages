# H-ui v4 的使用 
http://www.h-ui.net/v4/3.01-hui-typography.shtml
## 引用
在<head></head>中引用
    <!-- 正确引用 JS 文件 -->
    <script src="/static/lib/jquery/1.9.1/jquery.min.js"></script>
    <script src="/static/lib/layer/3.1.1/layer.js"></script>
    <script src="/static/lib/echarts/4.1.0.rc2/echarts.min.js"></script>

    <link href="/static/DataTables/datatables.min.css" rel="stylesheet">
    <script src="/static/DataTables/datatables.min.js"></script>
    <style>

    文件夹 
    项目\static

## 使用
  在<div><span>等标记使用h-ui定义好的class，如：
*  <div class="hui-row" style="height:20vh;display: flex;align-items: center; ">
            <div class="hui-col-xs-3" ></div>
*  <blockquote class="f-20 c-666">数据统计1</blockquote><!--class= f-20 hui定义20号字 c-666 辅助色-#666666灰色--> 


# 常用网站文档
## datatable
https://datatables.net.cn/examples/styling/
## h-ui v4.0
http://www.h-ui.net/v4/2.02-hui-row.shtml

# 常用HTML
css参考 https://developer.mozilla.org/zh-CN/docs/Web/CSS/flex-wrap

## 标准格式
<div id="container" class="container" style="display:flex;flex-direction:column;">
      <!--
        -- //一个div容器，采用display:flex Flex弹性布局，
        -- display:css flex Flex弹性布局
        -- /*css 文本排成行的方向 flex-direction: row; /* 类似于 <row>，但方向相反 flex-direction: row-reverse; /* 文本行堆叠的方向 flex-direction: column; /* 类似于 <column>，但方向相反 flex-direction: column-reverse;
      -->
    <div class="f-22" style="vertical-align: middle;"><span style="color:#007bff;">▎</span>用户管理</div>
        <!--
          -- 字号 H-ui 22号字，
          -- <span>无语义的行内元素，主要用于对文档中的部分内容进行分组
          -- vertical-align: middle; cssGrid 布局中，垂直居中
          -- align-items:center 在 css Grid 布局中，集中。
        -->
    <!-- 查询区域 -->
        <form id="searchForm" class="form-inline bk-gray radius" method="post" style="display:flex;padding:10px;background:#f7f7f7;" onsubmit="return checkSearchForm();">
                <div style="width:70%; display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
                      <!--
                        -- gap:10px；一个flex grid内部中所有的元素的相互间格子的宽度
                        -- flex-wrap:wrap;指定 flex 元素单行显示还是多行显示。是否允许换行，这个属性允许你控制行的堆叠方向。
                      -->
                <label>用户名：</label>
                <input type="text" name="username" class="hui-input-text" style="width:150px;" value="{{ request.form.get('username', '') }}">
                <label>姓名：</label>
                <input type="text" name="fullname" class="hui-input-text" style="width:150px;" value="{{ request.form.get('fullname', '') }}">
                <button type="submit" class="hui-btn hui-btn-primary radius">查询</button>
                <button type="button" class="hui-btn hui-btn-primary radius" onclick="clearSearch()">清除</button>
            </div>
            <div  style="width:40%; display:flex;justify-content:flex-end;">
                <button type="button" class="hui-btn hui-btn-primary radius"  onclick="addUser()">新增用户</button>
                      <!--
                        --  justify-content:flex-end grid中的item 从start开始还是从end开始排列
                        -- flex-wrap:wrap;指定 flex 元素单行显示还是多行显示。是否允许换行，这个属性允许你控制行的堆叠方向。
                      -->
            </div>
        </form>
    <!-- 内容区域 -->
    <div id="contentArea">
        <table id="userTable" class="table table-border table-hover table-bg radius display">
            <thead>
                <tr class="text-c">
                    <th>ID</th>
                    <th>用户名</th>
                    <th>姓名</th>
                    <th>角色</th>
                    <th>创建时间</th>
                    <th>创建人</th>
                    <th>备注</th>
                    <th>操作</th>
                </tr>
            </thead>
            <tbody>
                {% for user in users %}
                <tr class="text-c" data-userid="{{ user.id }}">
                    <td>{{ user.id }}</td>
                    <td>{{ user.username }}</td>
                    <td>{{ user.fullname }}</td>
                    <td>{{ user.role }}</td>
                    <td>{{ user.createtime.strftime('%Y/%m/%d %H:%M:%S') }}</td>
                    <td>{{ user.createuser }}</td>
                    <td>{{ user.remark }}</td>
                    <td>
                        <!-- 操作图标区 -->
                        <a href="javascript:void(0);" title="修改用户信息" onclick="editUser({{ user.id }})" style="text-decoration:none;">
                            <i class="hui-iconfont c-primary  f-18" >&#xe60c;</i>
                        </a>&nbsp;
                        <a href="javascript:void(0);" title="删除用户" onclick="deleteUser({{ user.id }})" style="text-decoration:none;">
                            <i class="hui-iconfont c-primary  f-18">&#xe6e2;</i>
                        </a>&nbsp;
                     <!--
                        <a href="javascript:void(0);" title="编辑用户权限" onclick="editUserRole({{ user.id }})" style="text-decoration:none;">
                            <i class="hui-iconfont c-primary f-18" >&#xe61d;</i>
                        </a>
                        -->
                    </td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
</div>

   