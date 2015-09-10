http://blog.miniasp.com/post/2007/11/12/Using-C-calculate-Chinese-Lunar-Calendar.aspx

.container-fluid {
    padding-right: 15px;
    padding-left: 15px;
    margin-right: auto;
    margin-left: auto;
}

----------------------------Layout-----------------------------------
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="utf-8" />
    <link href="~/favicon.ico" rel="shortcut icon" type="image/x-icon" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="">
    <meta name="author" content="">

    <title>測試網</title>

    <!-- Bootstrap Core CSS -->
    <link href="~/Content/bootstrap.css" rel="stylesheet"type="text/css">

    <!-- Custom CSS -->
    <link href="~/Content/sb-admin.css" rel="stylesheet"type="text/css">

    <!-- Morris Charts CSS -->
    <link href="~/Content/plugins/morris.css" rel="stylesheet"type="text/css">

    <!-- Custom Fonts -->
    <link href="~/Content/font-awesome/css/font-awesome.min.css" rel="stylesheet" type="text/css">

    <!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt IE 9]>
        <script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
        <script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
    <![endif]-->

    @Scripts.Render("~/bundles/jquery")
    
    <script type="text/javascript">
        function showProgressBar() {
            showProgress();
            showMaskFrame();
        }

        function showProgress() {
            var pWidth = $(document).width();
            var pHeight = $(window).height();
            var progress = $('#divProgress');
            progress.css({ 'z-index': 999999, 'top': (pHeight / 2) - (progress.height() / 2), 'left': (pWidth / 2) - (progress.width() / 2) });
            progress.show();
        }

        function showMaskFrame() {
            var mWidth = $(window).width();
            var mHeight = $(document).height();
            var maskFrame = $('#divMaskFrame');
            maskFrame.css({ 'z-index': 999999, 'opacity': 0.7, 'width': mWidth, 'height': mHeight });
            maskFrame.show();
        }
    </script>

</head>
<body style="margin-top:0;">

    <div id="wrapper">

        <!-- Navigation -->
        <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
            <!-- Brand and toggle get grouped for better mobile display -->
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-ex1-collapse">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="@Url.Action("Index", "EightText")">測試網</a>
            </div>
            <!-- Top Menu Items -->
            @*<ul class="nav navbar-right top-nav" style="display:none;">
                <li class="dropdown">
                    <a href="#" class="dropdown-toggle" data-toggle="dropdown"><i class="fa fa-envelope"></i> <b class="caret"></b></a>
                    <ul class="dropdown-menu message-dropdown">
                        <li class="message-preview">
                            <a href="#">
                                <div class="media">
                                    <span class="pull-left">
                                        <img class="media-object" src="http://placehold.it/50x50" alt="">
                                    </span>
                                    <div class="media-body">
                                        <h5 class="media-heading"><strong>John Smith</strong>
                                        </h5>
                                        <p class="small text-muted"><i class="fa fa-clock-o"></i> Yesterday at 4:32 PM</p>
                                        <p>Lorem ipsum dolor sit amet, consectetur...</p>
                                    </div>
                                </div>
                            </a>
                        </li>
                        <li class="message-preview">
                            <a href="#">
                                <div class="media">
                                    <span class="pull-left">
                                        <img class="media-object" src="http://placehold.it/50x50" alt="">
                                    </span>
                                    <div class="media-body">
                                        <h5 class="media-heading"><strong>John Smith</strong>
                                        </h5>
                                        <p class="small text-muted"><i class="fa fa-clock-o"></i> Yesterday at 4:32 PM</p>
                                        <p>Lorem ipsum dolor sit amet, consectetur...</p>
                                    </div>
                                </div>
                            </a>
                        </li>
                        <li class="message-preview">
                            <a href="#">
                                <div class="media">
                                    <span class="pull-left">
                                        <img class="media-object" src="http://placehold.it/50x50" alt="">
                                    </span>
                                    <div class="media-body">
                                        <h5 class="media-heading"><strong>John Smith</strong>
                                        </h5>
                                        <p class="small text-muted"><i class="fa fa-clock-o"></i> Yesterday at 4:32 PM</p>
                                        <p>Lorem ipsum dolor sit amet, consectetur...</p>
                                    </div>
                                </div>
                            </a>
                        </li>
                        <li class="message-footer">
                            <a href="#">Read All New Messages</a>
                        </li>
                    </ul>
                </li>
                <li class="dropdown">
                    <a href="#" class="dropdown-toggle" data-toggle="dropdown"><i class="fa fa-bell"></i> <b class="caret"></b></a>
                    <ul class="dropdown-menu alert-dropdown">
                        <li>
                            <a href="#">Alert Name <span class="label label-default">Alert Badge</span></a>
                        </li>
                        <li>
                            <a href="#">Alert Name <span class="label label-primary">Alert Badge</span></a>
                        </li>
                        <li>
                            <a href="#">Alert Name <span class="label label-success">Alert Badge</span></a>
                        </li>
                        <li>
                            <a href="#">Alert Name <span class="label label-info">Alert Badge</span></a>
                        </li>
                        <li>
                            <a href="#">Alert Name <span class="label label-warning">Alert Badge</span></a>
                        </li>
                        <li>
                            <a href="#">Alert Name <span class="label label-danger">Alert Badge</span></a>
                        </li>
                        <li class="divider"></li>
                        <li>
                            <a href="#">View All</a>
                        </li>
                    </ul>
                </li>
                <li class="dropdown">
                    <a href="#" class="dropdown-toggle" data-toggle="dropdown"><i class="fa fa-user"></i> John Smith <b class="caret"></b></a>
                    <ul class="dropdown-menu">
                        <li>
                            <a href="#"><i class="fa fa-fw fa-user"></i> Profile</a>
                        </li>
                        <li>
                            <a href="#"><i class="fa fa-fw fa-envelope"></i> Inbox</a>
                        </li>
                        <li>
                            <a href="#"><i class="fa fa-fw fa-gear"></i> Settings</a>
                        </li>
                        <li class="divider"></li>
                        <li>
                            <a href="#"><i class="fa fa-fw fa-power-off"></i> Log Out</a>
                        </li>
                    </ul>
                </li>
            </ul>*@

            <!-- Sidebar Menu Items - These collapse to the responsive navigation menu on small screens -->
            <div class="collapse navbar-collapse navbar-ex1-collapse">
                <ul class="nav navbar-nav side-nav">
                    <li class="active">
                        <a href="@Url.Action("Index", "EightText")"><i ></i>八字</a>
                    </li>
                    @*<li>
                        <a href="@Url.Action("GMDK", "EightText")"><i></i> 奇門遁甲</a>
                    </li>*@
                    @*<li>
                        <a href="tables.html"><i class="fa fa-fw fa-table"></i> Tables</a>
                    </li>
                    <li>
                        <a href="forms.html"><i class="fa fa-fw fa-edit"></i> Forms</a>
                    </li>
                    <li>
                        <a href="bootstrap-elements.html"><i class="fa fa-fw fa-desktop"></i> Bootstrap Elements</a>
                    </li>
                    <li>
                        <a href="bootstrap-grid.html"><i class="fa fa-fw fa-wrench"></i> Bootstrap Grid</a>
                    </li>
                    <li>
                        <a href="javascript:;" data-toggle="collapse" data-target="#demo"><i class="fa fa-fw fa-arrows-v"></i> Dropdown <i class="fa fa-fw fa-caret-down"></i></a>
                        <ul id="demo" class="collapse">
                            <li>
                                <a href="#">Dropdown Item</a>
                            </li>
                            <li>
                                <a href="#">Dropdown Item</a>
                            </li>
                        </ul>
                    </li>
                    <li>
                        <a href="blank-page.html"><i class="fa fa-fw fa-file"></i> Blank Page</a>
                    </li>
                    <li>
                        <a href="index-rtl.html"><i class="fa fa-fw fa-dashboard"></i> RTL Dashboard</a>
                    </li>*@
                </ul>
            </div>
            <!-- /.navbar-collapse -->
        </nav>

        <div id="page-wrapper">
            @RenderBody()
        </div>

    </div>

    <div id="divProgress" style="text-align: center; display: none; position: fixed; top: 50%; left: 50%;">
        <img id="imgLoading" src="Images/loading.gif" />
        <br />
        <font color="#1B3563" size="2px">資料處理中</font>
    </div>
    <div id="divMaskFrame" style="background-color: #F2F4F7; display: none; left: 0px; position: absolute; top: 0px;" />

    @Scripts.Render("~/bundles/bootstrap")
    <!-- Morris Charts JavaScript -->
    <script src="Scripts/plugins/morris/raphael.min.js"></script>

    @RenderSection("scripts", required: false)
</body>
</html>


----------------------------EightText View-----------------------------------
@model EightTextMVC.Controllers.EightTextController.EightTextModels

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout3.cshtml";
}

<script type="text/javascript">
    $(function () {
        $('#ddlMonth').change(function () {
            $.ajax({
                url: '@Url.Action("GetDayListItem")' + '?year=' + $('#ddlYear').val() + '&month=' + $(this).val(),
                type: 'GET',
                dataType: 'json',
                success: SetValue
            });
        });

        $('#ddlFleeting').change(function () {
            showProgressBar();
            $('#mode').val('3');
            $('form#formPost').submit();
        });

        $('#ResetBtn').click(function () {
            $('#divPanel1').show();
            $('#divPanel2').hide();
        });
    });

    function SetValue(data) {
        $('#ddlDay').empty();
        for (var i = 0; i < data.length; i++) {
            $('#ddlDay').append(
                $('<option></option>').attr('value', data[i].Value).text(data[i].Text)
            );
        }
    }

    function Run24Color(str) {
        $('#tb24 td').css({ 'background-color': '' });
        var list = str.split(',');
        for (var i = 0; i < str.length; i++) {
            var num = parseInt(list[i]);
            $('#tb24 td').eq(num).css({ 'background-color': 'yellow' });
        }
    }

    function RunClick() {
        $('#mode').val('1');
        $('#ddlFleeting').val('@DateTime.Now.Year');
        showProgressBar();
    }

    function RunFleeting() {
        $('.nav-tabs li a').attr('aria-expanded', 'false');
        $('.nav-tabs li a').eq(2).attr('aria-expanded', 'true');
        $('.nav-tabs li').removeClass('active');
        $('.nav-tabs li').eq(2).addClass('active');
        $('.tab-pane').removeClass('active');
        $('.tab-pane').eq(2).addClass('active');
    }
</script>

@using (Html.BeginForm("Index", "EightText", new { }, FormMethod.Post, new { @id="formPost", @class = "form-horizontal", role = "form" }))
{ 
    <div id="divPanel1">
        <div class="col-lg-12">
            <div class="row container-fluid" style="margin-top: 55px;">
                <h3 class="page-header" style="margin: 0; margin-top: 10px; margin-bottom: 10px;">八字 </h3>
            </div>
        </div>

        <div class="container-fluid">
            <div class="form-group">
                <label for="inputEmail3" class="col-sm-2 control-label">性別</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlSex", ViewBag.ddlSex != null ? (ViewBag.ddlSex as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label for="inputPassword3" class="col-sm-2 control-label">出生年</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlYear", ViewBag.ddlYear != null ? (ViewBag.ddlYear as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">出生月</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlMonth", ViewBag.ddlMonth != null ? (ViewBag.ddlMonth as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">出生日</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlDay", ViewBag.ddlDay != null ? (ViewBag.ddlDay as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">出生時間</label>
                <div class="col-sm-10">
                    <table>
                        <tr>
                            <td>
                                @Html.DropDownList("ddlHour", ViewBag.ddlHour != null ? (ViewBag.ddlHour as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                            </td>
                            <td>
                                <div class="col-sm-1" style="text-align: center; margin: 5px 0 5px 0;">:</div>
                            </td>
                            <td>
                                @Html.DropDownList("ddlMinute", ViewBag.ddlMinute != null ? (ViewBag.ddlMinute as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                            </td>
                        </tr>
                    </table>
                </div>
            </div>
            <div class="form-group">
                <div class="col-sm-offset-2 col-sm-10">
                    <button type="submit" class="btn btn-primary" id="submitBtn" onclick="RunClick();">送出</button>
                </div>
            </div>
        </div>
    </div>

    <div id="divPanel2" style="display: none; margin-top: 55px;">
        <ul class="nav nav-tabs" style="font-weight: bold;">
            <li class="active">
                <a href="#tab1" data-toggle="tab">命盤</a>
            </li>
            <li>
                <a href="#tab2" data-toggle="tab">基本</a>
            </li>
            <li>
                <a href="#tab3" data-toggle="tab">流年月</a>
            </li>
            <li>
                <a href="#tab4" data-toggle="tab">24節氣</a>
            </li>
        </ul>

        <div class="tab-content">
            <div class="tab-pane container-fluid active" id="tab1">
                @Html.Label("CustData", Model.CustData ?? string.Empty, new { @class = "control-label", @style = "font-size:16px;" })
                <input type="button" id="ResetBtn" value="重新輸入資料" />
                <h3>四柱八字</h3>
                <div>
                    <table class="table" border="1" style="border-color: black; font-size: 18px;">
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.Label10_Hour ?? string.Empty) + "<br />" + (Model.Label10_Hour2 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>日<br />主</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.Label10_Month ?? string.Empty) + "<br />" + (Model.Label10_Month2 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.Label10_Year ?? string.Empty) + "<br />" + (Model.Label10_Year2 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE7 ?? string.Empty) + "<br /><br />" + (Model.LabelE8 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE5 ?? string.Empty) + "<br /><br />" + (Model.LabelE6 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE3 ?? string.Empty) + "<br /><br />" + (Model.LabelE4 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE1 ?? string.Empty) + "<br /><br />" + (Model.LabelE2 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center; font-size: 12px;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideT4 ?? string.Empty) + "</label>")
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideTTen4 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center; font-size: 12px;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideT3 ?? string.Empty) + "</label>")
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideTTen3 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center; font-size: 12px;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideT2 ?? string.Empty) + "</label>")
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideTTen2 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center; font-size: 12px;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideT1 ?? string.Empty) + "</label>")
                                @Html.Raw("<label class='control-label'>" + (Model.LabelDHideTTen1 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                    </table>
                </div>
                <h3>大運</h3>
                <div>
                    <table class="table" border="1" style="border-color: black;">
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN8 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN7 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN6 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN5 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN4 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN3 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN2 ?? string.Empty + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + Model.LabelN1 ?? string.Empty + "</label>")
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB15 ?? string.Empty) + "<br />" + (Model.LabelB16 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB13 ?? string.Empty) + "<br />" + (Model.LabelB14 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB11 ?? string.Empty) + "<br />" + (Model.LabelB12 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB9 ?? string.Empty) + "<br />" + (Model.LabelB10 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB7 ?? string.Empty) + "<br />" + (Model.LabelB8 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB5 ?? string.Empty) + "<br />" + (Model.LabelB6 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB3 ?? string.Empty) + "<br />" + (Model.LabelB4 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelB1 ?? string.Empty) + "<br />" + (Model.LabelB2 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                    </table>
                </div>
                <br />
            </div>

            <div class="tab-pane container-fluid" id="tab2">
                <table style="font-size: 20px; margin-top: 10px;">
                    <tr>
                        <td>
                            @Html.Label("LabelSex", Model.LabelSex ?? string.Empty, new { @class = "control-label" })
                        </td>
                    </tr>
                    <tr>
                        <td>屬&nbsp;&nbsp;
                        @Html.Label("LabelChineseZodiac", Model.LabelChineseZodiac ?? string.Empty, new { @class = "control-label" })
                        </td>
                    </tr>
                    <tr>
                        <td>西曆:
                        @Html.Raw("<label class='control-label'>" + Model.ddlYear + "年" + Model.ddlMonth + "月" + Model.ddlDay + "日 " + Model.ddlHour + "時" + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td>節氣:
                        @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelDayBetween + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td>命宮:
                        @Html.Label("LabelLifePalaceT", Model.LabelLifePalaceT ?? string.Empty, new { @class = "control-label" })
                            @Html.Label("LabelLifePalaceD", Model.LabelLifePalaceD ?? string.Empty, new { @class = "control-label" })
                        </td>
                    </tr>
                    <tr>
                        <td>胎元:
                        @Html.Label("LabelFetusT", Model.LabelFetusT ?? string.Empty, new { @class = "control-label" })
                            @Html.Label("LabelFetusD", Model.LabelFetusD ?? string.Empty, new { @class = "control-label" })
                        </td>
                    </tr>
                    <tr>
                        <td>星座:
                        @Html.Label("LabelConstellationName", Model.LabelConstellationName ?? string.Empty, new { @class = "control-label" })
                        </td>
                    </tr>
                </table>
            </div>

            <div class="tab-pane container-fluid" id="tab3">
                <h2 style="display: inline-flex;">流年: &nbsp @Html.DropDownList("ddlFleeting", ViewBag.ddlFleeting != null ? (ViewBag.ddlFleeting as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;", @onchange = "showProgressBar();" })  &nbsp年</h2>
                <h3>@(Model.ddlFleeting)年太歲神煞</h3>
                <table style="font-size: 16px;">
                    <tr>
                        <td>
                            <label class="control-label" style="font-weight: normal;">吉神:</label>
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFleetingGood + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td>
                            <label class="control-label" style="font-weight: normal;">兇神:</label>
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFleetingBad + "</label>")
                        </td>
                    </tr>
                </table>

                <h3>@(Model.ddlFleeting)年流月神煞</h3>
                <table style="font-size: 16px;">
                    <tr>
                        <td>祿元:
                        @Html.Raw("<label class='control-label'>" + Model.LabelLuYuan + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td>文昌:
                        @Html.Raw("<label class='control-label'>" + Model.LabelWenchang + "</label>")
                        </td>
                    </tr>
                </table>
                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT4 + "<br />" + Model.LabelFlowMonthTenD4 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT4 + "<br />" + Model.LabelFlowMonthD4 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT3 + "<br />" + Model.LabelFlowMonthTenD3 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT3 + "<br />" + Model.LabelFlowMonthD3 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT2 + "<br />" + Model.LabelFlowMonthTenD2 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT2 + "<br />" + Model.LabelFlowMonthD2 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT1 + "<br />" + Model.LabelFlowMonthTenD1 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT1 + "<br />" + Model.LabelFlowMonthD1 + "<br />月</label>")
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood4 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad4 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood3 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad3 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood2 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad2 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood1 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad1 + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT8 + "<br />" + Model.LabelFlowMonthTenD8 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT8 + "<br />" + Model.LabelFlowMonthD8 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT7 + "<br />" + Model.LabelFlowMonthTenD7 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT7 + "<br />" + Model.LabelFlowMonthD7 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT6 + "<br />" + Model.LabelFlowMonthTenD6 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT6 + "<br />" + Model.LabelFlowMonthD6 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT5 + "<br />" + Model.LabelFlowMonthTenD5 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT5 + "<br />" + Model.LabelFlowMonthD5 + "<br />月</label>")
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood8 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad8 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood7 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad7 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood6 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad6 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood5 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad5 + "</label>")
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT12 + "<br />" + Model.LabelFlowMonthTenD12 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT12 + "<br />" + Model.LabelFlowMonthD12 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT11 + "<br />" + Model.LabelFlowMonthTenD11 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT11 + "<br />" + Model.LabelFlowMonthD1 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT10 + "<br />" + Model.LabelFlowMonthTenD10 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT10 + "<br />" + Model.LabelFlowMonthD10 + "<br />月</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0; vertical-align: inherit">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthTenT9 + "<br />" + Model.LabelFlowMonthTenD9 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label'>" + Model.LabelFlowMonthT9 + "<br />" + Model.LabelFlowMonthD9 + "<br />月</label>")
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">吉神</td>
                        <td style="border-color: black; text-align: center; padding: 0;">兇神</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood12 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad12 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood11 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad11 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood10 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad10 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthGood9 + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Raw("<label class='control-label' style='vertical-align:top;'>" + Model.LabelFlowMonthBad9 + "</label>")
                        </td>
                    </tr>
                </table>
            </div>

            <div class="tab-pane" id="tab4">
                <h3 class="container-fluid">@Html.Label("Label24", Model.Label24 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })</h3>
                <table class="table" border="1" style="border-color: black;" id="tb24">
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">子<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">亥<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">戌<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">酉<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">申<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">未<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">午<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">巳<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">辰<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">卯<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">寅<br />
                            月</td>
                        <td style="border-color: black; text-align: center; padding: 0;">丑<br />
                            月</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">大<br />
                            雪</td>
                        <td style="border-color: black; text-align: center; padding: 0;">立<br />
                            冬</td>
                        <td style="border-color: black; text-align: center; padding: 0;">寒<br />
                            露</td>
                        <td style="border-color: black; text-align: center; padding: 0;">白<br />
                            露</td>
                        <td style="border-color: black; text-align: center; padding: 0;">立<br />
                            秋</td>
                        <td style="border-color: black; text-align: center; padding: 0;">小<br />
                            暑</td>
                        <td style="border-color: black; text-align: center; padding: 0;">芒<br />
                            種</td>
                        <td style="border-color: black; text-align: center; padding: 0;">立<br />
                            夏</td>
                        <td style="border-color: black; text-align: center; padding: 0;">清<br />
                            明</td>
                        <td style="border-color: black; text-align: center; padding: 0;">驚<br />
                            螫</td>
                        <td style="border-color: black; text-align: center; padding: 0; color: red;">立<br />
                            春</td>
                        <td style="border-color: black; text-align: center; padding: 0;">小<br />
                            寒</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_23", Model.Label24_23 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_21", Model.Label24_21 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_19", Model.Label24_19 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_17", Model.Label24_17 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_15", Model.Label24_15 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_13", Model.Label24_13 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_11", Model.Label24_11 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_9", Model.Label24_9 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_7", Model.Label24_5 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_5", Model.Label24_5 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_3", Model.Label24_3 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_1", Model.Label24_1 ?? string.Empty, new { @class = "control-label", @style = "font-size: 14px;" })
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">冬<br />
                            至</td>
                        <td style="border-color: black; text-align: center; padding: 0;">小<br />
                            雪</td>
                        <td style="border-color: black; text-align: center; padding: 0;">霜<br />
                            降</td>
                        <td style="border-color: black; text-align: center; padding: 0;">秋<br />
                            分</td>
                        <td style="border-color: black; text-align: center; padding: 0;">處<br />
                            暑</td>
                        <td style="border-color: black; text-align: center; padding: 0;">大<br />
                            暑</td>
                        <td style="border-color: black; text-align: center; padding: 0;">夏<br />
                            至</td>
                        <td style="border-color: black; text-align: center; padding: 0;">小<br />
                            滿</td>
                        <td style="border-color: black; text-align: center; padding: 0;">穀<br />
                            雨</td>
                        <td style="border-color: black; text-align: center; padding: 0;">春<br />
                            分</td>
                        <td style="border-color: black; text-align: center; padding: 0;">雨<br />
                            水</td>
                        <td style="border-color: black; text-align: center; padding: 0;">大<br />
                            寒</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_24", Model.Label24_24 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_22", Model.Label24_22 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_20", Model.Label24_20 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_18", Model.Label24_18 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_16", Model.Label24_16 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_14", Model.Label24_14 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_12", Model.Label24_12 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_10", Model.Label24_10 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_8", Model.Label24_8 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_6", Model.Label24_6 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_4", Model.Label24_4 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                        <td style="border-color: black; text-align: center; padding: 0;">
                            @Html.Label("Label24_2", Model.Label24_2 ?? string.Empty, new { @class = "control-label", @style = "font-size: 12px;" })
                        </td>
                    </tr>
                </table>
                <br />
                <br />
            </div>
        </div>
    </div>
    
    <input type="hidden" id="mode" name="mode" />
}
@Html.Raw(ViewBag.message)
@Html.Raw(ViewBag.message2)
@Html.Raw(ViewBag.message3)


----------------------------GMDK-----------------------------------

@model EightTextMVC.Controllers.EightTextController.EightTextModels

@{
    ViewBag.Title = "GMDK";
    Layout = "~/Views/Shared/_Layout3.cshtml";
}

<script type="text/javascript">
    $(function () {
        $('#ResetBtn').click(function () {
            $('#divPanel1').show();
            $('#divPanel2').hide();
        });
    });
</script>

@using (Html.BeginForm("GMDK", "EightText", new { }, FormMethod.Post, new { @class = "form-horizontal", role = "form" }))
{ 
    <div class="container-fluid">
        <div class="row" style="margin-top: 55px;">
            <div class="col-lg-12">
                <h2 class="page-header" style="margin: 0; margin-bottom: 10px;">奇門遁甲</h2>
            </div>
        </div>

        <div id="divPanel1">
            <div class="form-group">
                <label for="inputPassword3" class="col-sm-2 control-label">年</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlYear", ViewBag.ddlYear != null ? (ViewBag.ddlYear as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">月</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlMonth", ViewBag.ddlMonth != null ? (ViewBag.ddlMonth as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">日</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlDay", ViewBag.ddlDay != null ? (ViewBag.ddlDay as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">時間</label>
                <div class="col-sm-10 row">
                    <div class="col-sm-2">
                        @Html.DropDownList("ddlHour", ViewBag.ddlHour != null ? (ViewBag.ddlHour as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "col-sm-1 form-control" })
                    </div>
                    <div class="col-sm-1" style="text-align: center; margin: 5px 0 5px 0;">:</div>
                    <div class="col-sm-2">
                        @Html.DropDownList("ddlMinute", ViewBag.ddlMinute != null ? (ViewBag.ddlMinute as List<SelectListItem>) : new List<SelectListItem>(), new { @class = " col-sm-1 form-control" })
                    </div>
                </div>
            </div>
            <div class="form-group">
                <div class="col-sm-offset-2 col-sm-10">
                    <button type="submit" class="btn btn-default" onclick="showProgressBar();">送出</button>
                </div>
            </div>
        </div>

        <div id="divPanel2" style="display:none;">
            @Html.Label("CustData", Model.CustData ?? string.Empty, new { @class = "control-label" })
            <input type="button" id="ResetBtn" value="重新輸入資料" />
            <h3>四柱</h3>
            <div>
                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">分</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">日</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">月</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">年</h4></td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                            @Html.Raw("<label class='control-label'>" + (Model.LabelE7 ?? string.Empty) + "<br /><br />" + (Model.LabelE8 ?? string.Empty) + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center;">
                            @Html.Raw("<label class='control-label'>" + (Model.LabelE5 ?? string.Empty) + "<br /><br />" + (Model.LabelE6 ?? string.Empty) + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center;">
                            @Html.Raw("<label class='control-label'>" + (Model.LabelE3 ?? string.Empty) + "<br /><br />" + (Model.LabelE4 ?? string.Empty) + "</label>")
                        </td>
                        <td style="border-color: black; text-align: center;">
                            @Html.Raw("<label class='control-label'>" + (Model.LabelE1 ?? string.Empty) + "<br /><br />" + (Model.LabelE2 ?? string.Empty) + "</label>")
                        </td>
                    </tr>
                </table>
            </div>
            <h3>時盤</h3>
            <div>
                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">東南方</td>
                        <td style="border-color: black; text-align: center;">南方</td>
                        <td style="border-color: black; text-align: center;">西南方</td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">東方</td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">西方</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">東北方</td>
                        <td style="border-color: black; text-align: center;">北方</td>
                        <td style="border-color: black; text-align: center;">西北方</td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                </table>
            </div>
        </div>
    </div>
}
@Html.Raw(ViewBag.message2)

