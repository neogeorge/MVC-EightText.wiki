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


----------------------------Controller-----------------------------------

using EightTextMVC.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace EightTextMVC.Controllers
{
    public class EightTextController : Controller
    {
        #region Property / Member Variable

        #region gLunarHoliDay
        
        // 位元陣列 gLanarHoliDay 存放每年的二十四節氣對應的陽曆日期
        // 每年的二十四節氣對應的陽曆日期幾乎固定，平均分佈於十二個月中
        // 1月 2月 3月 4月 5月 6月
        // 小寒 大寒 立春 雨水 驚蟄 春分 清明 谷雨 立夏 小滿 芒種 夏至
        // 7月 8月 9月 10月 11月 12月
        // 小暑 大暑 立秋 處暑 白露 秋分 寒露 霜降 立冬 小雪 大雪 冬至
        //*********************************************************************************
        // 節氣無任何確定規律,所以只好建立表格對應
        //**********************************************************************************}
        // 數據格式說明:
        // 如 1901 年的節氣為
        // 1月 2月 3月 4月 5月 6月 7月 8月 9月 10月 11月 12月
        // 6, 21, 4, 19, 6, 21, 5, 21, 6,22, 6,22, 8, 23, 8, 24, 8, 24, 8, 24, 8, 23, 8, 22
        // 9, 6, 11,4, 9, 6, 10,6, 9,7, 9,7, 7, 8, 7, 9, 7, 9, 7, 9, 7, 8, 7, 15
        // 上面第一行數據為每月節氣對應日期,15減去每月第一個節氣,每月第二個節氣減去15得第二行
        // 這樣每月兩個節氣對應數據都小於16,每月用一個陣列元素存放
        // 高位元(high-bit)存放第一個節氣數據,低位元(low-bit)存放第二個節氣的數據,可得下表
        byte[] gLunarHoliDay ={
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1901
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x87, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1902
              0x96, 0xA5, 0x87, 0x96, 0x87, 0x87, 0x79, 0x69, 0x69, 0x69, 0x78, 0x78, //1903
              0x86, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x78, 0x87, //1904
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1905
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1906
              0x96, 0xA5, 0x87, 0x96, 0x87, 0x87, 0x79, 0x69, 0x69, 0x69, 0x78, 0x78, //1907
              0x86, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1908
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1909
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1910
              0x96, 0xA5, 0x87, 0x96, 0x87, 0x87, 0x79, 0x69, 0x69, 0x69, 0x78, 0x78, //1911
              0x86, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1912
              0x95, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1913
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1914
              0x96, 0xA5, 0x97, 0x96, 0x97, 0x87, 0x79, 0x79, 0x69, 0x69, 0x78, 0x78, //1915
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1916
              0x95, 0xB4, 0x96, 0xA6, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x87, //1917
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x77, //1918
              0x96, 0xA5, 0x97, 0x96, 0x97, 0x87, 0x79, 0x79, 0x69, 0x69, 0x78, 0x78, //1919
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1920
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x87, //1921
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x77, //1922
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x87, 0x79, 0x79, 0x69, 0x69, 0x78, 0x78, //1923
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1924
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x87, //1925
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1926
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x87, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1927
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1928
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1929
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1930
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x87, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1931
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1932
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1933
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1934
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1935
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1936
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1937
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1938
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1939
              0x96, 0xA5, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1940
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1941
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1942
              0x96, 0xA4, 0x96, 0x96, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1943
              0x96, 0xA5, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1944
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1945
              0x95, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x77, //1946
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1947
              0x96, 0xA5, 0xA6, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //1948
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x79, 0x78, 0x79, 0x77, 0x87, //1949
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x77, //1950
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x79, 0x79, 0x79, 0x69, 0x78, 0x78, //1951
              0x96, 0xA5, 0xA6, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //1952
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1953
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x78, 0x79, 0x78, 0x68, 0x78, 0x87, //1954
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1955
              0x96, 0xA5, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //1956
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1957
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1958
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1959
              0x96, 0xA4, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1960
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1961
              0x96, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1962
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1963
              0x96, 0xA4, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1964
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1965
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1966
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1967
              0x96, 0xA4, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1968
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1969
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1970
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x79, 0x69, 0x78, 0x77, //1971
              0x96, 0xA4, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1972
              0xA5, 0xB5, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1973
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1974
              0x96, 0xB4, 0x96, 0xA6, 0x97, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x77, //1975
              0x96, 0xA4, 0xA5, 0xB5, 0xA6, 0xA6, 0x88, 0x89, 0x88, 0x78, 0x87, 0x87, //1976
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //1977
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x78, 0x87, //1978
              0x96, 0xB4, 0x96, 0xA6, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x77, //1979
              0x96, 0xA4, 0xA5, 0xB5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1980
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x77, 0x87, //1981
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1982
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x78, 0x79, 0x78, 0x69, 0x78, 0x77, //1983
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x87, //1984
              0xA5, 0xB4, 0xA6, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //1985
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1986
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x79, 0x78, 0x69, 0x78, 0x87, //1987
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //1988
              0xA5, 0xB4, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1989
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //1990
              0x95, 0xB4, 0x96, 0xA5, 0x86, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1991
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //1992
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1993
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1994
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x76, 0x78, 0x69, 0x78, 0x87, //1995
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //1996
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //1997
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //1998
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //1999
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2000
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2001
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //2002
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //2003
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2004
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2005
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2006
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x69, 0x78, 0x87, //2007
              0x96, 0xB4, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x87, 0x78, 0x87, 0x86, //2008
              0xA5, 0xB3, 0xA5, 0xB5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2009
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2010
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x78, 0x87, //2011
              0x96, 0xB4, 0xA5, 0xB5, 0xA5, 0xA6, 0x87, 0x88, 0x87, 0x78, 0x87, 0x86, //2012
              0xA5, 0xB3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x87, //2013
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2014
              0x95, 0xB4, 0x96, 0xA5, 0x96, 0x97, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //2015
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x87, 0x88, 0x87, 0x78, 0x87, 0x86, //2016
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x87, //2017
              0xA5, 0xB4, 0xA6, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2018
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //2019
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x86, //2020
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2021
              0xA5, 0xB4, 0xA5, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2022
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x79, 0x77, 0x87, //2023
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x96, //2024
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2025
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2026
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //2027
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x96, //2028
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2029
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2030
              0xA5, 0xB4, 0x96, 0xA5, 0x96, 0x96, 0x88, 0x78, 0x78, 0x78, 0x87, 0x87, //2031
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x96, //2032
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x86, //2033
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x78, 0x88, 0x78, 0x87, 0x87, //2034
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2035
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x96, //2036
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x86, //2037
              0xA5, 0xB3, 0xA5, 0xA5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2038
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2039
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x96, //2040
              0xA5, 0xC3, 0xA5, 0xB5, 0xA5, 0xA6, 0x87, 0x88, 0x87, 0x78, 0x87, 0x86, //2041
              0xA5, 0xB3, 0xA5, 0xB5, 0xA6, 0xA6, 0x88, 0x88, 0x88, 0x78, 0x87, 0x87, //2042
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2043
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x88, 0x87, 0x96, //2044
              0xA5, 0xC3, 0xA5, 0xB4, 0xA5, 0xA6, 0x87, 0x88, 0x87, 0x78, 0x87, 0x86, //2045
              0xA5, 0xB3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x88, 0x78, 0x87, 0x87, //2046
              0xA5, 0xB4, 0x96, 0xA5, 0xA6, 0x96, 0x88, 0x88, 0x78, 0x78, 0x87, 0x87, //2047
              0x95, 0xB4, 0xA5, 0xB4, 0xA5, 0xA5, 0x97, 0x87, 0x87, 0x88, 0x86, 0x96, //2048
              0xA4, 0xC3, 0xA5, 0xA5, 0xA5, 0xA6, 0x97, 0x87, 0x87, 0x78, 0x87, 0x86, //2049
              0xA5, 0xC3, 0xA5, 0xB5, 0xA6, 0xA6, 0x87, 0x88, 0x78, 0x78, 0x87, 0x87}; //2050

        #endregion

        private const ushort START_YEAR = 1901;

        private const ushort END_YEAR = 2050;

        private string[] ConstellationName =
              {
              "白羊座", "金牛座", "雙子座",
              "巨蟹座", "獅子座", "處女座",
              "天秤座", "天蠍座", "射手座",
              "摩羯座", "水瓶座", "雙魚座"};

        public class EightTextModels
        {
            public string ddlSex { get; set; }
            public string ddlYear { get; set; }
            public string ddlMonth { get; set; }
            public string ddlDay { get; set; }
            public string ddlHour { get; set; }
            public string ddlMinute { get; set; }
            public string ddlFleeting { get; set; }
            public string mode { get; set;}
            public string CustData { get; set; }
            public string LabelE1 { get; set; }
            public string LabelE2 { get; set; }
            public string LabelE3 { get; set; }
            public string LabelE4 { get; set; }
            public string LabelE5 { get; set; }
            public string LabelE6 { get; set; }
            public string LabelE7 { get; set; }
            public string LabelE8 { get; set; }
            public string LabelN1 { get; set; }
            public string LabelN2 { get; set; }
            public string LabelN3 { get; set; }
            public string LabelN4 { get; set; }
            public string LabelN5 { get; set; }
            public string LabelN6 { get; set; }
            public string LabelN7 { get; set; }
            public string LabelN8 { get; set; }
            public string LabelB1 { get; set; }
            public string LabelB2 { get; set; }
            public string LabelB3 { get; set; }
            public string LabelB4 { get; set; }
            public string LabelB5 { get; set; }
            public string LabelB6 { get; set; }
            public string LabelB7 { get; set; }
            public string LabelB8 { get; set; }
            public string LabelB9 { get; set; }
            public string LabelB10 { get; set; }
            public string LabelB11 { get; set; }
            public string LabelB12 { get; set; }
            public string LabelB13 { get; set; }
            public string LabelB14 { get; set; }
            public string LabelB15 { get; set; }
            public string LabelB16 { get; set; }
            public string Label24 { get; set; }
            public string Label24_1 { get; set; }
            public string Label24_2 { get; set; }
            public string Label24_3 { get; set; }
            public string Label24_4 { get; set; }
            public string Label24_5 { get; set; }
            public string Label24_6 { get; set; }
            public string Label24_7 { get; set; }
            public string Label24_8 { get; set; }
            public string Label24_9 { get; set; }
            public string Label24_10 { get; set; }
            public string Label24_11 { get; set; }
            public string Label24_12 { get; set; }
            public string Label24_13 { get; set; }
            public string Label24_14 { get; set; }
            public string Label24_15 { get; set; }
            public string Label24_16 { get; set; }
            public string Label24_17 { get; set; }
            public string Label24_18 { get; set; }
            public string Label24_19 { get; set; }
            public string Label24_20 { get; set; }
            public string Label24_21 { get; set; }
            public string Label24_22 { get; set; }
            public string Label24_23 { get; set; }
            public string Label24_24 { get; set; }
            public string Label10_Year { get; set; }
            public string Label10_Year2 { get; set; }
            public string Label10_Month { get; set; }
            public string Label10_Month2 { get; set; }
            public string Label10_Hour { get; set; }
            public string Label10_Hour2 { get; set; }
            public string LabelGT1 { get; set; }
            public string LabelGT2 { get; set; }
            public string LabelGT3 { get; set; }
            public string LabelGT4 { get; set; }
            public string LabelGT5 { get; set; }
            public string LabelGT6 { get; set; }
            public string LabelGT7 { get; set; }
            public string LabelGT8 { get; set; }
            public string LabelGT9 { get; set; }
            public string LabelGD1 { get; set; }
            public string LabelGD2 { get; set; }
            public string LabelGD3 { get; set; }
            public string LabelGD4 { get; set; }
            public string LabelGD5 { get; set; }
            public string LabelGD6 { get; set; }
            public string LabelGD7 { get; set; }
            public string LabelGD8 { get; set; }
            public string LabelGD9 { get; set; }
            public string LabelDHideT1 { get; set; }
            public string LabelDHideT2 { get; set; }
            public string LabelDHideT3 { get; set; }
            public string LabelDHideT4 { get; set; }
            public string LabelDHideTTen1 { get; set; }
            public string LabelDHideTTen2 { get; set; }
            public string LabelDHideTTen3 { get; set; }
            public string LabelDHideTTen4 { get; set; }
            public string LabelLifePalaceT { get; set; }
            public string LabelLifePalaceD { get; set; }
            public string LabelConstellationName { get; set; }
            public string LabelChineseZodiac { get; set; }
            public string LabelSex { get; set; }
            public string LabelDayBetween { get; set; }
            public string LabelFetusT { get; set; }
            public string LabelFetusD { get; set; }
            public string LabelFleetingGood { get; set; }
            public string LabelFleetingBad { get; set; }
            public string LabelFlowMonthGood1 { get; set; }
            public string LabelFlowMonthGood2 { get; set; }
            public string LabelFlowMonthGood3 { get; set; }
            public string LabelFlowMonthGood4 { get; set; }
            public string LabelFlowMonthGood5 { get; set; }
            public string LabelFlowMonthGood6 { get; set; }
            public string LabelFlowMonthGood7 { get; set; }
            public string LabelFlowMonthGood8 { get; set; }
            public string LabelFlowMonthGood9 { get; set; }
            public string LabelFlowMonthGood10 { get; set; }
            public string LabelFlowMonthGood11 { get; set; }
            public string LabelFlowMonthGood12 { get; set; }
            public string LabelFlowMonthBad1 { get; set; }
            public string LabelFlowMonthBad2 { get; set; }
            public string LabelFlowMonthBad3 { get; set; }
            public string LabelFlowMonthBad4 { get; set; }
            public string LabelFlowMonthBad5 { get; set; }
            public string LabelFlowMonthBad6 { get; set; }
            public string LabelFlowMonthBad7 { get; set; }
            public string LabelFlowMonthBad8 { get; set; }
            public string LabelFlowMonthBad9 { get; set; }
            public string LabelFlowMonthBad10 { get; set; }
            public string LabelFlowMonthBad11 { get; set; }
            public string LabelFlowMonthBad12 { get; set; }
            public string LabelLuYuan { get; set; }
            public string LabelWenchang { get; set; }
            public string LabelFlowMonthT1 { get; set; }
            public string LabelFlowMonthT2 { get; set; }
            public string LabelFlowMonthT3 { get; set; }
            public string LabelFlowMonthT4 { get; set; }
            public string LabelFlowMonthT5 { get; set; }
            public string LabelFlowMonthT6 { get; set; }
            public string LabelFlowMonthT7 { get; set; }
            public string LabelFlowMonthT8 { get; set; }
            public string LabelFlowMonthT9 { get; set; }
            public string LabelFlowMonthT10 { get; set; }
            public string LabelFlowMonthT11 { get; set; }
            public string LabelFlowMonthT12 { get; set; }
            public string LabelFlowMonthD1 { get; set; }
            public string LabelFlowMonthD2 { get; set; }
            public string LabelFlowMonthD3 { get; set; }
            public string LabelFlowMonthD4 { get; set; }
            public string LabelFlowMonthD5 { get; set; }
            public string LabelFlowMonthD6 { get; set; }
            public string LabelFlowMonthD7 { get; set; }
            public string LabelFlowMonthD8 { get; set; }
            public string LabelFlowMonthD9 { get; set; }
            public string LabelFlowMonthD10 { get; set; }
            public string LabelFlowMonthD11 { get; set; }
            public string LabelFlowMonthD12 { get; set; }
            public string LabelFlowMonthTenT1 { get; set; }
            public string LabelFlowMonthTenT2 { get; set; }
            public string LabelFlowMonthTenT3 { get; set; }
            public string LabelFlowMonthTenT4 { get; set; }
            public string LabelFlowMonthTenT5 { get; set; }
            public string LabelFlowMonthTenT6 { get; set; }
            public string LabelFlowMonthTenT7 { get; set; }
            public string LabelFlowMonthTenT8 { get; set; }
            public string LabelFlowMonthTenT9 { get; set; }
            public string LabelFlowMonthTenT10 { get; set; }
            public string LabelFlowMonthTenT11 { get; set; }
            public string LabelFlowMonthTenT12 { get; set; }
            public string LabelFlowMonthTenD1 { get; set; }
            public string LabelFlowMonthTenD2 { get; set; }
            public string LabelFlowMonthTenD3 { get; set; }
            public string LabelFlowMonthTenD4 { get; set; }
            public string LabelFlowMonthTenD5 { get; set; }
            public string LabelFlowMonthTenD6 { get; set; }
            public string LabelFlowMonthTenD7 { get; set; }
            public string LabelFlowMonthTenD8 { get; set; }
            public string LabelFlowMonthTenD9 { get; set; }
            public string LabelFlowMonthTenD10 { get; set; }
            public string LabelFlowMonthTenD11 { get; set; }
            public string LabelFlowMonthTenD12 { get; set; }
        }

        #endregion

        #region Event Handle

        #region Index

        public ActionResult Index(EightTextModels model)
        {
            this.GetSexList();
            this.GetYearList();
            this.GetMonthList();
            this.GetDayList(null, null);
            this.GetHourList();
            this.GetMinuteList();
            this.GetFleetingList();

            if (string.IsNullOrEmpty(model.ddlFleeting))
                model.ddlFleeting = DateTime.Now.Year.ToString();

            return View(model);
        }

        [HttpPost]
        public ActionResult Index(EightTextModels model, int? page = 1)
        {
            model.Label24 = model.ddlYear + "年的24節氣";
            Get24Days(ref model);

            #region Get Eight Text

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = GetYearT(tStr);
            model.LabelE2 = GetYearD(num.ToString());
            model.LabelE4 = GetMonthD(model);
            model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);

            if (model.LabelE4 == "丑" || (model.ddlMonth == "01" && model.LabelE4 == "子"))
            {
                int iS2 = iS - 1;
                tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
                num = iS2 % 12;

                model.LabelE1 = GetYearT(tStr);
                model.LabelE2 = GetYearD(num.ToString());
                model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);
            }

            string tDayStr = string.Empty, dDayStr = string.Empty, tenGodStr = string.Empty;
            GetDay(iS.ToString(), model.ddlMonth, model.ddlDay, ref tDayStr, ref dDayStr);
            model.LabelE5 = tDayStr;
            model.LabelE6 = dDayStr;
            model.LabelE8 = GetTimeD(iS.ToString(), model.ddlMonth, model.ddlDay, model.ddlHour, model.ddlMinute);
            model.LabelE7 = GetTimeT(model.LabelE5, model.LabelE8);

            model.LabelDHideT1 = GetDHideT(model.LabelE2, model.LabelE5, ref tenGodStr);
            model.LabelDHideTTen1 = tenGodStr;
            model.LabelDHideT2 = GetDHideT(model.LabelE4, model.LabelE5, ref tenGodStr);
            model.LabelDHideTTen2 = tenGodStr;
            model.LabelDHideT3 = GetDHideT(model.LabelE6, model.LabelE5, ref tenGodStr);
            model.LabelDHideTTen3 = tenGodStr;
            model.LabelDHideT4 = GetDHideT(model.LabelE8, model.LabelE5, ref tenGodStr);
            model.LabelDHideTTen4 = tenGodStr;

            GetLifePalace(ref model);
            model.LabelLifePalaceT = GetMonthT(model.LabelE1, model.LabelLifePalaceD);

            model.LabelChineseZodiac = GetChineseZodiac(model.LabelE2);

            GetFetus(ref model);

            GetFleetingShenSha(ref model);
            GetFlowMonthShenSha(ref model);
            GetFlowMonthShenShaText(ref model);
            GetFlowMonthTen(ref model);

            #endregion

            #region Get Dayun

            bool isBack = false;
            int iYearT = GetTNum(model.LabelE1);
            int iMonthT = GetTNum(model.LabelE3);
            int iMonthD = GetDNum(model.LabelE4);

            if (model.ddlSex == "1")
            {
                if (!CheckOddNumber(iYearT))
                {
                    isBack = true;
                    model.LabelSex = "陰 乾造";
                }
                else
                {
                    model.LabelSex = "陽 乾造";
                }
            }
            else
            {
                if (CheckOddNumber(iYearT))
                {
                    isBack = true;
                    model.LabelSex = "陽 坤造";
                }
                else
                {
                    model.LabelSex = "陰 坤造";
                }
            }

            GetTex(ref model, iMonthT, iMonthD, isBack);
            GetN(ref model, isBack);

            #endregion

            #region Get Ten God

            string tenYear = GetTenGod(model.LabelE5, model.LabelE1);
            string tenMonth = GetTenGod(model.LabelE5, model.LabelE3);
            string tentHour = GetTenGod(model.LabelE5, model.LabelE7);
            model.Label10_Year = tenYear.Substring(0, 1);
            model.Label10_Year2 = tenYear.Substring(1, 1);
            model.Label10_Month = tenMonth.Substring(0, 1);
            model.Label10_Month2 = tenMonth.Substring(1, 1);
            model.Label10_Hour = tentHour.Substring(0, 1);
            model.Label10_Hour2 = tentHour.Substring(1, 1);

            #endregion

            #region ConstellationName
            model.LabelConstellationName = GetConstellationName(model);
            #endregion

            model.CustData = "國曆 " + model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay + "/" + " " + model.LabelE8 + "時";
            ViewBag.message2 = @"<script type='text/javascript' language='javascript'>$('#divPanel1').hide();$('#divPanel2').show();</script>";

            if (model.mode != "1")
                ViewBag.message3 = @"<script type='text/javascript' language='javascript'>RunFleeting();</script>";
            else
                ViewBag.message3 = "";

            return Index(model);
        }

        /// <summary>
        /// 前台出生月下拉選單異動時要呼叫依月份判斷有幾日的function
        /// </summary>
        /// <param name="year">年</param>
        /// <param name="month">月</param>
        /// <returns></returns>
        public ActionResult GetDayListItem(string year = null, string month = null)
        {
            return Json(GetDaySelectListItem(year, month), JsonRequestBehavior.AllowGet);
        }

        #endregion

        #region GMDK

        public ActionResult GMDK(EightTextModels model)
        {
            this.GetSexList();
            this.GetYearList();
            this.GetMonthList();
            this.GetDayList(null, null);
            this.GetHourList();
            this.GetMinuteList();
            return View(model);
        }

        [HttpPost]
        public ActionResult GMDK(EightTextModels model, int? page = 1)
        {
            Get24Days(ref model);

            #region Get Eight Text

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = GetYearT(tStr);
            model.LabelE2 = GetYearD(num.ToString());
            model.LabelE4 = GetMonthD(model);
            model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);

            if (model.LabelE4 == "丑" || (model.ddlMonth == "1" && model.LabelE4 == "子"))
            {
                int iS2 = iS - 1;
                tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
                num = iS2 % 12;

                model.LabelE1 = GetYearT(tStr);
                model.LabelE2 = GetYearD(num.ToString());
                model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);
            }

            string tDayStr = string.Empty, dDayStr = string.Empty;
            GetDay(iS.ToString(), model.ddlMonth, model.ddlDay, ref tDayStr, ref dDayStr);
            model.LabelE5 = tDayStr;
            model.LabelE6 = dDayStr;
            model.LabelE8 = GetTimeD(iS.ToString(), model.ddlMonth, model.ddlDay, model.ddlHour, model.ddlMinute);
            model.LabelE7 = GetTimeT(model.LabelE5, model.LabelE8);

            #endregion

            model.CustData = "國曆 " + model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay + "/" + " " + model.LabelE8 + "時";
            ViewBag.message2 = @"<script type='text/javascript' language='javascript'>$('#divPanel1').hide();$('#divPanel2').show();</script>";

            return Index(model);
        }

        #endregion

        #endregion

        #region Private function

        #region Get DropDownList

        /// <summary>
        /// 取得性別下拉資料
        /// </summary>
        private void GetSexList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            SelectListItem si = new SelectListItem();
            si.Text = "男";
            si.Value = "1";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "女";
            si.Value = "2";
            liList.Add(si);
            ViewBag.ddlSex = liList;
        }

        /// <summary>
        /// 取得出生年下拉資料
        /// </summary>
        private void GetYearList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            int nowYear = DateTime.Now.Year;

            for (int i = nowYear; i <= nowYear && i > 1900; i--)
            {
                if (i == 0)
                    break;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = i.ToString();
                liList.Add(li);
            }

            ViewBag.ddlYear = liList;
        }

        /// <summary>
        /// 取得出生月下拉資料
        /// </summary>
        private void GetMonthList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 1; i <= 12; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlMonth = liList;
        }

        /// <summary>
        /// 取得出生日下拉資料
        /// </summary>
        /// <param name="year"></param>
        /// <param name="month"></param>
        private void GetDayList(string year = null, string month = null)
        {
            List<SelectListItem> liList = GetDaySelectListItem(year, month);
            ViewBag.ddlDay = liList;
        }

        /// <summary>
        /// 取得出生日下拉資料(依月份判斷有幾日, ex:28日,30日,31日)
        /// </summary>
        /// <param name="year">出生年</param>
        /// <param name="month">出生月</param>
        /// <returns></returns>
        public List<SelectListItem> GetDaySelectListItem(string year = null, string month = null)
        {
            int iYear = 0, iRunNum = 0;
            bool bRunMonth = false;

            if (!string.IsNullOrEmpty(year))
            {
                iYear = int.Parse(year);

                if (iYear % 4 == 0)
                    bRunMonth = true;
            }

            if (month == "4" || month == "6" || month == "9" || month == "11")
            {
                iRunNum = 30;
            }
            else if (month == "2")
            {
                if (bRunMonth)
                    iRunNum = 29;
                else
                    iRunNum = 28;
            }
            else
            {
                iRunNum = 31;
            }

            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 1; i <= iRunNum; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            return liList;
        }

        /// <summary>
        /// 取得出生時下拉資料
        /// </summary>
        private void GetHourList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 0; i <= 23; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlHour = liList;
        }

        /// <summary>
        /// 取得出生分下拉資料
        /// </summary>
        private void GetMinuteList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 0; i <= 59; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlMinute = liList;
        }

        /// <summary>
        /// 取得流年下拉資料(含當下年及前五年跟後五年)
        /// </summary>
        private void GetFleetingList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            int nowYear = DateTime.Now.Year;

            for (int i = (nowYear + 5); i <= (nowYear + 5) && i >= (nowYear - 5); i--)
            {
                if (i == 0)
                    break;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = i.ToString();
                liList.Add(li);
            }
            ViewBag.ddlFleeting = liList;
        }

        #endregion

        #region Get Eight Text

        /// <summary>
        /// 取得八字年干
        /// </summary>
        /// <param name="tStr">出生西元年的個位數</param>
        /// <returns></returns>
        private string GetYearT(string tStr)
        {
            string result = string.Empty;
            switch (tStr)
            {
                case "1":
                    result = "辛";
                    break;
                case "2":
                    result = "壬";
                    break;
                case "3":
                    result = "癸";
                    break;
                case "4":
                    result = "甲";
                    break;
                case "5":
                    result = "乙";
                    break;
                case "6":
                    result = "丙";
                    break;
                case "7":
                    result = "丁";
                    break;
                case "8":
                    result = "戊";
                    break;
                case "9":
                    result = "己";
                    break;
                case "0":
                    result = "庚";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得八字年支
        /// </summary>
        /// <param name="dStr">出生西元年除以12後-餘數的個位數</param>
        /// <returns></returns>
        private string GetYearD(string dStr)
        {
            string result = string.Empty;
            switch (dStr)
            {
                case "4":
                    result = "子";
                    break;
                case "5":
                    result = "丑";
                    break;
                case "6":
                    result = "寅";
                    break;
                case "7":
                    result = "卯";
                    break;
                case "8":
                    result = "辰";
                    break;
                case "9":
                    result = "巳";
                    break;
                case "10":
                    result = "午";
                    break;
                case "11":
                    result = "未";
                    break;
                case "0":
                    result = "申";
                    break;
                case "1":
                    result = "酉";
                    break;
                case "2":
                    result = "戌";
                    break;
                case "3":
                    result = "亥";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得八字月干
        /// </summary>
        /// <param name="yTStr">八字年干</param>
        /// <param name="dStr">八字月支</param>
        /// <returns></returns>
        private string GetMonthT(string yTStr, string dStr)
        {
            string result = string.Empty, tStr = string.Empty;
            if (yTStr == "甲" || yTStr == "己")
            {
                tStr = "丙";
            }
            else if (yTStr == "乙" || yTStr == "庚")
            {
                tStr = "戊";
            }
            else if (yTStr == "丙" || yTStr == "辛")
            {
                tStr = "庚";
            }
            else if (yTStr == "丁" || yTStr == "壬")
            {
                tStr = "壬";
            }
            else if (yTStr == "戊" || yTStr == "癸")
            {
                tStr = "甲";
            }

            result = GetMonthTTxt(tStr, dStr);

            return result;
        }

        /// <summary>
        /// 取得八字月干文字(五虎遁)
        /// </summary>
        /// <param name="tStr">八字年干</param>
        /// <param name="dStr">八字月支</param>
        /// <returns></returns>
        private string GetMonthTTxt(string tStr, string dStr)
        {
            string result = string.Empty;
            int iDDefault = 3;
            int iT = GetTNum(tStr);
            int iD = GetDNum(dStr);

            for (int i = 1; i <= 12; i++)
            {
                if (iT > 10)
                    iT = 1;

                if (iDDefault > 12)
                    iDDefault = 1;

                if (iDDefault == iD)
                    break;
                iT++;
                iDDefault++;
            }

            result = GetT(iT.ToString());

            return result;
        }

        /// <summary>
        /// 取得八字月支
        /// </summary>
        /// <param name="model"></param>
        /// <returns></returns>
        private string GetMonthD(EightTextModels model)
        {
            string result = string.Empty;
            string hmStr = " 00:00";
            //1 月份
            int iYear = int.Parse(model.ddlYear);
            string dayStr = string.Empty, day2Str = string.Empty, dayStr2 = string.Empty, day2Str2 = string.Empty, color24Str = string.Empty;
            Get24TB(iYear - 1, 12, ref dayStr, ref day2Str);
            Get24TB(iYear + 1, 1, ref dayStr2, ref day2Str2);

            DateTime cDate = Convert.ToDateTime(model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay + " " + model.ddlHour + ":" + model.ddlMinute);

            if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr))
            {
                result = "寅";
                color24Str = "'10,22,34,46,58'";
                model.LabelDayBetween = string.Format("立春({0})<br/>至<br/>驚螫({1})", model.Label24_3, model.Label24_5);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr))
            {
                result = "卯";
                color24Str = "'9,21,33,45,57'";
                model.LabelDayBetween = string.Format("驚螫({0})<br/>至<br/>清明({1})", model.Label24_5, model.Label24_7);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr))
            {
                result = "辰";
                color24Str = "'8,20,32,44,56'";
                model.LabelDayBetween = string.Format("清明({0})<br/>至<br/>立夏({1})", model.Label24_7, model.Label24_9);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr))
            {
                result = "巳";
                color24Str = "'7,19,31,43,55'";
                model.LabelDayBetween = string.Format("立夏({0})<br/>至<br/>芒種({1})", model.Label24_9, model.Label24_11);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr))
            {
                result = "午";
                color24Str = "'6,18,30,42,54'";
                model.LabelDayBetween = string.Format("芒種({0})<br/>至<br/>小暑({1})", model.Label24_11, model.Label24_13);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr))
            {
                result = "未";
                color24Str = "'5,17,29,41,53'";
                model.LabelDayBetween = string.Format("小暑({0})<br/>至<br/>立秋({1})", model.Label24_13, model.Label24_15);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr))
            {
                result = "申";
                color24Str = "'4,16,28,40,52'";
                model.LabelDayBetween = string.Format("立秋({0})<br/>至<br/>白露({1})", model.Label24_15, model.Label24_17);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr))
            {
                result = "酉";
                color24Str = "'3,15,27,39,51'";
                model.LabelDayBetween = string.Format("白露({0})<br/>至<br/>寒露({1})", model.Label24_17, model.Label24_19);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr))
            {
                result = "戌";
                color24Str = "'2,14,26,38,50'";
                model.LabelDayBetween = string.Format("寒露({0})<br/>至<br/>立冬({1})", model.Label24_19, model.Label24_21);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr))
            {
                result = "亥";
                color24Str = "'1,13,25,37,49'";
                model.LabelDayBetween = string.Format("立冬({0})<br/>至<br/>大雪({1})", model.Label24_21, model.Label24_23);
            }
            else if (Convert.ToDateTime((iYear - 1).ToString() + "/" + dayStr + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr))
            {
                result = "子";
                color24Str = "'0,12,24,36,48'";
                model.LabelDayBetween = string.Format("大雪({0})<br/>至<br/>小寒({1})", dayStr, model.Label24_1);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr) <= cDate && cDate < Convert.ToDateTime((iYear + 1).ToString() + "/" + dayStr2 + hmStr))
            {
                result = "子";
                color24Str = "'0,12,24,36,48'";
                model.LabelDayBetween = string.Format("大雪({0})<br/>至<br/>小寒({1})", model.Label24_23, dayStr2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr))
            {
                result = "丑";
                color24Str = "'11,23,35,47,59'";
                model.LabelDayBetween = string.Format("小寒({0})<br/>至<br/>立夏({1})", model.Label24_1, model.Label24_3);
            }

            ViewBag.message = string.Format(@"<script type='text/javascript' language='javascript'>Run24Color({0});</script>", color24Str);

            return result;
        }

        /// <summary>
        /// 取得八字日干支
        /// </summary>
        /// <param name="year">出生年</param>
        /// <param name="month">出生月</param>
        /// <param name="day">出生日</param>
        /// <param name="tStr">回傳的八字日干</param>
        /// <param name="dStr">回傳的八字日支</param>
        private void GetDay(string year, string month, string day, ref string tStr, ref string dStr)
        {
            string result = string.Empty;
            int iYear = int.Parse(year);
            DateTime firstDate = Convert.ToDateTime(year + "/1/1");
            DateTime cDate = Convert.ToDateTime(year + "/" + month + "/" + day);
            TimeSpan ts = cDate - firstDate;
            int totalDays = Convert.ToInt32(ts.TotalDays);
            double tdDouble = (iYear - 1900) * 5.25 + (totalDays + 1) + 9.25;
            tdDouble = Math.Round(tdDouble, MidpointRounding.AwayFromZero);

            int iTD = Convert.ToInt32(tdDouble) % 60;
            string iTStr = iTD.ToString().Substring(iTD.ToString().Length - 1, 1);
            tStr = GetT(iTStr);
            int iD = 0;

            if (iTD > 12)
            {
                iD = iTD % 12;
            }
            else
            {
                iD = iTD;
            }
            dStr = GetD(iD.ToString());
        }

        /// <summary>
        /// 取得八字時支
        /// </summary>
        /// <param name="year">出生年</param>
        /// <param name="month">出生月</param>
        /// <param name="day">出生日</param>
        /// <param name="hour">出生時</param>
        /// <param name="minute">出生分</param>
        /// <returns></returns>
        private string GetTimeD(string year, string month, string day, string hour, string minute)
        {
            string result = string.Empty;
            string ymdStr = year + "/" + month + "/" + day + " ";
            DateTime cDate = Convert.ToDateTime(ymdStr + hour + ":" + minute);

            if (Convert.ToDateTime(ymdStr + "01:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "03:00"))
            {
                result = "丑";
            }
            else if (Convert.ToDateTime(ymdStr + "03:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "05:00"))
            {
                result = "寅";
            }
            else if (Convert.ToDateTime(ymdStr + "05:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "07:00"))
            {
                result = "卯";
            }
            else if (Convert.ToDateTime(ymdStr + "07:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "09:00"))
            {
                result = "辰";
            }
            else if (Convert.ToDateTime(ymdStr + "09:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "11:00"))
            {
                result = "巳";
            }
            else if (Convert.ToDateTime(ymdStr + "11:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "13:00"))
            {
                result = "午";
            }
            else if (Convert.ToDateTime(ymdStr + "13:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "15:00"))
            {
                result = "未";
            }
            else if (Convert.ToDateTime(ymdStr + "15:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "17:00"))
            {
                result = "申";
            }
            else if (Convert.ToDateTime(ymdStr + "17:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "19:00"))
            {
                result = "酉";
            }
            else if (Convert.ToDateTime(ymdStr + "19:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "21:00"))
            {
                result = "戌";
            }
            else if (Convert.ToDateTime(ymdStr + "21:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "23:00"))
            {
                result = "亥";
            }
            else if ((Convert.ToDateTime(ymdStr + "23:00") <= cDate.AddDays(1) && cDate < Convert.ToDateTime(ymdStr + "01:00")) ||
                (Convert.ToDateTime(ymdStr + "00:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "00:00").AddYears(1)))
            {
                result = "子";
            }

            return result;
        }

        /// <summary>
        /// 取得八字時干
        /// </summary>
        /// <param name="yTStr">八字日干</param>
        /// <param name="dStr">八字時支</param>
        /// <returns></returns>
        private string GetTimeT(string yTStr, string dStr)
        {
            string result = string.Empty, tStr = string.Empty;
            if (yTStr == "甲" || yTStr == "己")
            {
                tStr = "甲";
            }
            else if (yTStr == "乙" || yTStr == "庚")
            {
                tStr = "丙";
            }
            else if (yTStr == "丙" || yTStr == "辛")
            {
                tStr = "戊";
            }
            else if (yTStr == "丁" || yTStr == "壬")
            {
                tStr = "庚";
            }
            else if (yTStr == "戊" || yTStr == "癸")
            {
                tStr = "壬";
            }

            result = GetTimeTTxt(tStr, dStr);

            return result;
        }

        /// <summary>
        /// 取得八字時干文字(五鼠遁)
        /// </summary>
        /// <param name="tStr">八字日干</param>
        /// <param name="dStr">八字時支</param>
        /// <returns></returns>
        private string GetTimeTTxt(string tStr, string dStr)
        {
            string result = string.Empty;
            int iDDefault = 1;
            int iT = GetTNum(tStr);
            int iD = GetDNum(dStr);

            for (int i = 1; i <= 12; i++)
            {
                if (iT > 10)
                    iT = 1;

                if (iDDefault == iD)
                    break;
                iT++;
                iDDefault++;
            }

            result = GetT(iT.ToString());

            return result;
        }

        /// <summary>
        /// 取得天干
        /// </summary>
        /// <param name="tStr">天干數</param>
        /// <returns></returns>
        private string GetT(string tStr)
        {
            string result = string.Empty;
            switch (tStr)
            {
                case "1":
                    result = "甲";
                    break;
                case "2":
                    result = "乙";
                    break;
                case "3":
                    result = "丙";
                    break;
                case "4":
                    result = "丁";
                    break;
                case "5":
                    result = "戊";
                    break;
                case "6":
                    result = "己";
                    break;
                case "7":
                    result = "庚";
                    break;
                case "8":
                    result = "辛";
                    break;
                case "9":
                    result = "壬";
                    break;
                case "10":
                    result = "癸";
                    break;
                case "0":
                    result = "癸";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得天干數
        /// </summary>
        /// <param name="tStr">天干</param>
        /// <returns></returns>
        private int GetTNum(string tStr)
        {
            int result = 0;
            switch (tStr)
            {
                case "甲":
                    result = 1;
                    break;
                case "乙":
                    result = 2;
                    break;
                case "丙":
                    result = 3;
                    break;
                case "丁":
                    result = 4;
                    break;
                case "戊":
                    result = 5;
                    break;
                case "己":
                    result = 6;
                    break;
                case "庚":
                    result = 7;
                    break;
                case "辛":
                    result = 8;
                    break;
                case "壬":
                    result = 9;
                    break;
                case "癸":
                    result = 10;
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得地支
        /// </summary>
        /// <param name="dStr">地支數</param>
        /// <returns></returns>
        private string GetD(string dStr)
        {
            string result = string.Empty;
            switch (dStr)
            {
                case "1":
                    result = "子";
                    break;
                case "2":
                    result = "丑";
                    break;
                case "3":
                    result = "寅";
                    break;
                case "4":
                    result = "卯";
                    break;
                case "5":
                    result = "辰";
                    break;
                case "6":
                    result = "巳";
                    break;
                case "7":
                    result = "午";
                    break;
                case "8":
                    result = "未";
                    break;
                case "9":
                    result = "申";
                    break;
                case "10":
                    result = "酉";
                    break;
                case "11":
                    result = "戌";
                    break;
                case "12":
                    result = "亥";
                    break;
                case "0":
                    result = "亥";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得地支數
        /// </summary>
        /// <param name="dStr">地支</param>
        /// <returns></returns>
        private int GetDNum(string dStr)
        {
            int result = 0;
            switch (dStr)
            {
                case "子":
                    result = 1;
                    break;
                case "丑":
                    result = 2;
                    break;
                case "寅":
                    result = 3;
                    break;
                case "卯":
                    result = 4;
                    break;
                case "辰":
                    result = 5;
                    break;
                case "巳":
                    result = 6;
                    break;
                case "午":
                    result = 7;
                    break;
                case "未":
                    result = 8;
                    break;
                case "申":
                    result = 9;
                    break;
                case "酉":
                    result = 10;
                    break;
                case "戌":
                    result = 11;
                    break;
                case "亥":
                    result = 12;
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得地支藏干
        /// </summary>
        /// <param name="dStr">地支</param>
        /// <param name="mainStr">八字日干</param>
        /// <param name="tenGodStr">回傳的地支藏干</param>
        /// <returns></returns>
        private string GetDHideT(string dStr, string mainStr, ref string tenGodStr)
        {
            string result = string.Empty;
            switch (dStr)
            {
                case "子":
                    result = "癸";
                    tenGodStr = GetTenGod(mainStr, "癸");
                    break;
                case "丑":
                    result = "己<br/><br/>癸<br/><br/>辛";
                    tenGodStr = GetTenGod(mainStr, "己");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "癸");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "辛");
                    break;
                case "寅":
                    result = "甲<br/><br/>丙<br/><br/>戊";
                    tenGodStr = GetTenGod(mainStr, "甲");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "丙");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "戊");
                    break;
                case "卯":
                    result = "乙";
                    tenGodStr = GetTenGod(mainStr, "乙");
                    break;
                case "辰":
                    result = "戊<br/><br/>乙<br/><br/>癸";
                    tenGodStr = GetTenGod(mainStr, "戊");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "乙");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "癸");
                    break;
                case "巳":
                    result = "丙<br/><br/>戊<br/><br/>庚";
                    tenGodStr = GetTenGod(mainStr, "丙");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "戊");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "庚");
                    break;
                case "午":
                    result = "丁<br/><br/>己";
                    tenGodStr = GetTenGod(mainStr, "丁");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "己");
                    break;
                case "未":
                    result = "己<br/><br/>丁<br/><br/>乙";
                    tenGodStr = GetTenGod(mainStr, "己");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "丁");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "乙");
                    break;
                case "申":
                    result = "庚<br/><br/>壬<br/><br/>戊";
                    tenGodStr = GetTenGod(mainStr, "庚");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "壬");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "戊");
                    break;
                case "酉":
                    result = "辛";
                    tenGodStr = GetTenGod(mainStr, "辛");
                    break;
                case "戌":
                    result = "戊<br/><br/>辛<br/><br/>丁";
                    tenGodStr = GetTenGod(mainStr, "戊");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "辛");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "丁");
                    break;
                case "亥":
                    result = "壬<br/><br/>甲";
                    tenGodStr = GetTenGod(mainStr, "壬");
                    tenGodStr += "<br/><br/>" + GetTenGod(mainStr, "甲");
                    break;
            }

            return result;
        }

        #endregion

        #region Get Dayun

        /// <summary>
        /// 判斷是否為奇數(奇數為天干, 偶數為地支)
        /// </summary>
        /// <param name="num"></param>
        /// <returns></returns>
        private bool CheckOddNumber(int num)
        {
            return (num % 2 == 1);
        }

        /// <summary>
        /// 取得大運干支(目前設定有8個大運)
        /// </summary>
        /// <param name="model"></param>
        /// <param name="i1"></param>
        /// <param name="i2"></param>
        /// <param name="isBack"></param>
        private void GetTex(ref EightTextModels model, int i1, int i2, bool isBack)
        {
            for (int lblCount = 1; lblCount <= 16; lblCount++)
            {
                if (!isBack)
                {
                    if (CheckOddNumber(lblCount))
                    {
                        if (i1 < 10)
                            i1++;
                        else
                            i1 = 1;
                    }
                    else
                    {
                        if (i2 < 12)
                            i2++;
                        else
                            i2 = 1;
                    }
                }
                else
                {
                    if (CheckOddNumber(lblCount))
                    {
                        if (i1 > 1)
                            i1--;
                        else
                            i1 = 10;
                    }
                    else
                    {
                        if (i2 > 1)
                            i2--;
                        else
                            i2 = 12;
                    }
                }

                if (lblCount == 1)
                    model.LabelB1 = GetT(i1.ToString());
                else if (lblCount == 2)
                    model.LabelB2 = GetD(i2.ToString());
                else if (lblCount == 3)
                    model.LabelB3 = GetT(i1.ToString());
                else if (lblCount == 4)
                    model.LabelB4 = GetD(i2.ToString());
                else if (lblCount == 5)
                    model.LabelB5 = GetT(i1.ToString());
                else if (lblCount == 6)
                    model.LabelB6 = GetD(i2.ToString());
                else if (lblCount == 7)
                    model.LabelB7 = GetT(i1.ToString());
                else if (lblCount == 8)
                    model.LabelB8 = GetD(i2.ToString());
                else if (lblCount == 9)
                    model.LabelB9 = GetT(i1.ToString());
                else if (lblCount == 10)
                    model.LabelB10 = GetD(i2.ToString());
                else if (lblCount == 11)
                    model.LabelB11 = GetT(i1.ToString());
                else if (lblCount == 12)
                    model.LabelB12 = GetD(i2.ToString());
                else if (lblCount == 13)
                    model.LabelB13 = GetT(i1.ToString());
                else if (lblCount == 14)
                    model.LabelB14 = GetD(i2.ToString());
                else if (lblCount == 15)
                    model.LabelB15 = GetT(i1.ToString());
                else if (lblCount == 16)
                    model.LabelB16 = GetD(i2.ToString());
            }
        }

        /// <summary>
        /// 取得大運(目前設定有8個大運)
        /// </summary>
        /// <param name="model"></param>
        /// <param name="isBack"></param>
        private void GetN(ref EightTextModels model, bool isBack)
        {
            string hmStr = " 00:00";
            //1 月份
            int iYear = int.Parse(model.ddlYear);
            string dayStr = string.Empty, day2Str = string.Empty, dayStr2 = string.Empty, day2Str2 = string.Empty;
            Get24TB(iYear - 1, 12, ref dayStr, ref day2Str);
            Get24TB(iYear + 1, 1, ref dayStr2, ref day2Str2);

            DateTime dt1 = new DateTime(), dt2 = new DateTime();
            DateTime cDate = Convert.ToDateTime(model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay);

            if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_5 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_7 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_9 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_11 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_13 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_15 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_17 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_19 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_21 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime((iYear - 1).ToString() + "/" + dayStr + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr).AddYears(-1), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr) <= cDate && cDate < Convert.ToDateTime((iYear + 1).ToString() + "/" + dayStr2 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_23 + hmStr), Convert.ToDateTime((iYear + 1).ToString() + "/" + dayStr2 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr))
            {
                GetDT12(Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr), Convert.ToDateTime(model.ddlYear + "/" + model.Label24_3 + hmStr), cDate, isBack, ref dt1, ref dt2);
            }

            TimeSpan ts = dt2 - dt1;
            int iN = Convert.ToInt32(Math.Floor((Math.Floor(ts.TotalDays) / 3))) + 1;
            GetNText(iN, ref model);
        }

        /// <summary>
        /// 取得計算大運歲數的要減日期與被減日期
        /// </summary>
        /// <param name="startDt">出生日節氣起</param>
        /// <param name="endDt">出生日節氣迄</param>
        /// <param name="cDate">出生日</param>
        /// <param name="IsBack">是否要逆轉計算</param>
        /// <param name="dt1">回傳的要減日期</param>
        /// <param name="dt2">回傳的被減日期</param>
        private void GetDT12(DateTime startDt, DateTime endDt, DateTime cDate, bool IsBack, ref DateTime dt1, ref DateTime dt2)
        {
            if (IsBack)
            {
                dt2 = cDate;
                dt1 = startDt;
            }
            else
            {
                dt2 = endDt;
                dt1 = cDate;
            }
        }

        /// <summary>
        /// 取得大運歲數(目前設定有8個大運)
        /// </summary>
        /// <param name="iN"></param>
        /// <param name="model"></param>
        private void GetNText(int iN, ref EightTextModels model)
        {
            int lblCount = iN;

            for (int i = 1; i <= 8; i++)
            {
                string result = lblCount.ToString() + "<br/>歲";

                if (i == 1)
                    model.LabelN1 = result;
                else if (i == 2)
                    model.LabelN2 = result;
                else if (i == 3)
                    model.LabelN3 = result;
                else if (i == 4)
                    model.LabelN4 = result;
                else if (i == 5)
                    model.LabelN5 = result;
                else if (i == 6)
                    model.LabelN6 = result;
                else if (i == 7)
                    model.LabelN7 = result;
                else if (i == 8)
                    model.LabelN8 = result;

                lblCount = lblCount + 10;
            }
        }

        #endregion

        #region Get 24 Days
        
        /// <summary>
        /// 取得24節氣
        /// </summary>
        /// <param name="model"></param>
        private void Get24Days(ref EightTextModels model)
        {
            int iYear = Convert.ToInt32(model.ddlYear);
            int iMonth, iDay, iDay2;
            byte Flag;

            for (int i = 1; i <= 12; i++)
            {
                iMonth = i;
                Flag = gLunarHoliDay[(iYear - START_YEAR) * 12 + iMonth - 1];

                for (int lblCount = 1; lblCount <= 24; lblCount++)
                {
                    string day = string.Empty;
                    if (lblCount == (((i - 1) * 2) + 1))
                    {
                        iDay = 15 - ((Flag >> 4) & 0x0f);
                        day = iMonth.ToString() + "/" + iDay;

                        if (lblCount == 1)
                            model.Label24_1 = day;
                        else if (lblCount == 3)
                            model.Label24_3 = day;
                        else if (lblCount == 5)
                            model.Label24_5 = day;
                        else if (lblCount == 7)
                            model.Label24_7 = day;
                        else if (lblCount == 9)
                            model.Label24_9 = day;
                        else if (lblCount == 11)
                            model.Label24_11 = day;
                        else if (lblCount == 13)
                            model.Label24_13 = day;
                        else if (lblCount == 15)
                            model.Label24_15 = day;
                        else if (lblCount == 17)
                            model.Label24_17 = day;
                        else if (lblCount == 19)
                            model.Label24_19 = day;
                        else if (lblCount == 21)
                            model.Label24_21 = day;
                        else if (lblCount == 23)
                            model.Label24_23 = day;
                    }
                    else if (lblCount == (((i - 1) * 2) + 2))
                    {
                        iDay2 = (Flag & 0x0f) + 15;
                        day = iMonth.ToString() + "/" + iDay2;

                        if (lblCount == 2)
                            model.Label24_2 = day;
                        else if (lblCount == 4)
                            model.Label24_4 = day;
                        else if (lblCount == 6)
                            model.Label24_6 = day;
                        else if (lblCount == 8)
                            model.Label24_8 = day;
                        else if (lblCount == 10)
                            model.Label24_10 = day;
                        else if (lblCount == 12)
                            model.Label24_12 = day;
                        else if (lblCount == 14)
                            model.Label24_14 = day;
                        else if (lblCount == 16)
                            model.Label24_16 = day;
                        else if (lblCount == 18)
                            model.Label24_18 = day;
                        else if (lblCount == 20)
                            model.Label24_20 = day;
                        else if (lblCount == 22)
                            model.Label24_22 = day;
                        else if (lblCount == 24)
                            model.Label24_24 = day;
                    }
                }
            }
        }

        /// <summary>
        /// 取得指定年月的節令與中氣
        /// </summary>
        /// <param name="iYear">年</param>
        /// <param name="iMonth">月</param>
        /// <param name="day">回傳的節令</param>
        /// <param name="day2">回傳的中氣</param>
        private void Get24TB(int iYear, int iMonth, ref string day, ref string day2)
        {
            int iDay, iDay2;
            byte Flag = gLunarHoliDay[(iYear - START_YEAR) * 12 + iMonth - 1];

            iDay = 15 - ((Flag >> 4) & 0x0f);
            day = iMonth.ToString() + "/" + iDay;

            iDay2 = (Flag & 0x0f) + 15;
            day2 = iMonth.ToString() + "/" + iDay2;
        }

        #endregion

        #region Get Ten God

        /// <summary>
        /// 取得十神
        /// </summary>
        /// <param name="mainStr"></param>
        /// <param name="otherStr"></param>
        /// <returns></returns>
        private string GetTenGod(string mainStr, string otherStr)
        {
            string result = string.Empty;

            #region Ten God

            #region 甲

            if (mainStr == "甲")
            {
                switch(otherStr)
                {
                    case "甲":
                        result = "比肩";
                        break;
                    case "乙":
                        result = "劫財";
                        break;
                    case "丙":
                        result = "食神";
                        break;
                    case "丁":
                        result = "傷官";
                        break;
                    case "戊":
                        result = "偏財";
                        break;
                    case "己":
                        result = "正財";
                        break;
                    case "庚":
                        result = "七殺";
                        break;
                    case "辛":
                        result = "正官";
                        break;
                    case "壬":
                        result = "偏印";
                        break;
                    case "癸":
                        result = "正印";
                        break;
                }
            }

            #endregion

            #region 乙

            if (mainStr == "乙")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "劫財";
                        break;
                    case "乙":
                        result = "比肩";
                        break;
                    case "丙":
                        result = "傷官";
                        break;
                    case "丁":
                        result = "食神";
                        break;
                    case "戊":
                        result = "正財";
                        break;
                    case "己":
                        result = "偏財";
                        break;
                    case "庚":
                        result = "正官";
                        break;
                    case "辛":
                        result = "七殺";
                        break;
                    case "壬":
                        result = "正印";
                        break;
                    case "癸":
                        result = "偏印";
                        break;
                }
            }

            #endregion

            #region 丙

            if (mainStr == "丙")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "偏印";
                        break;
                    case "乙":
                        result = "正印";
                        break;
                    case "丙":
                        result = "比肩";
                        break;
                    case "丁":
                        result = "劫財";
                        break;
                    case "戊":
                        result = "食神";
                        break;
                    case "己":
                        result = "傷官";
                        break;
                    case "庚":
                        result = "偏財";
                        break;
                    case "辛":
                        result = "正財";
                        break;
                    case "壬":
                        result = "七殺";
                        break;
                    case "癸":
                        result = "正官";
                        break;
                }
            }

            #endregion

            #region 丁

            if (mainStr == "丁")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "正印";
                        break;
                    case "乙":
                        result = "偏印";
                        break;
                    case "丙":
                        result = "劫財";
                        break;
                    case "丁":
                        result = "比肩";
                        break;
                    case "戊":
                        result = "傷官";
                        break;
                    case "己":
                        result = "食神";
                        break;
                    case "庚":
                        result = "正財";
                        break;
                    case "辛":
                        result = "偏財";
                        break;
                    case "壬":
                        result = "正官";
                        break;
                    case "癸":
                        result = "七殺";
                        break;
                }
            }

            #endregion

            #region 戊

            if (mainStr == "戊")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "七殺";
                        break;
                    case "乙":
                        result = "正官";
                        break;
                    case "丙":
                        result = "偏印";
                        break;
                    case "丁":
                        result = "正印";
                        break;
                    case "戊":
                        result = "比肩";
                        break;
                    case "己":
                        result = "劫財";
                        break;
                    case "庚":
                        result = "食神";
                        break;
                    case "辛":
                        result = "傷官";
                        break;
                    case "壬":
                        result = "偏財";
                        break;
                    case "癸":
                        result = "正財";
                        break;
                }
            }

            #endregion

            #region 己

            if (mainStr == "己")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "正官";
                        break;
                    case "乙":
                        result = "七殺";
                        break;
                    case "丙":
                        result = "正印";
                        break;
                    case "丁":
                        result = "偏印";
                        break;
                    case "戊":
                        result = "劫財";
                        break;
                    case "己":
                        result = "比肩";
                        break;
                    case "庚":
                        result = "傷官";
                        break;
                    case "辛":
                        result = "食神";
                        break;
                    case "壬":
                        result = "正財";
                        break;
                    case "癸":
                        result = "偏財";
                        break;
                }
            }

            #endregion

            #region 庚

            if (mainStr == "庚")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "偏財";
                        break;
                    case "乙":
                        result = "正財";
                        break;
                    case "丙":
                        result = "七殺";
                        break;
                    case "丁":
                        result = "正官";
                        break;
                    case "戊":
                        result = "偏印";
                        break;
                    case "己":
                        result = "正印";
                        break;
                    case "庚":
                        result = "比肩";
                        break;
                    case "辛":
                        result = "劫財";
                        break;
                    case "壬":
                        result = "食神";
                        break;
                    case "癸":
                        result = "傷官";
                        break;
                }
            }

            #endregion

            #region 辛

            if (mainStr == "辛")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "正財";
                        break;
                    case "乙":
                        result = "偏財";
                        break;
                    case "丙":
                        result = "正官";
                        break;
                    case "丁":
                        result = "七殺";
                        break;
                    case "戊":
                        result = "正印";
                        break;
                    case "己":
                        result = "偏印";
                        break;
                    case "庚":
                        result = "劫財";
                        break;
                    case "辛":
                        result = "比肩";
                        break;
                    case "壬":
                        result = "傷官";
                        break;
                    case "癸":
                        result = "食神";
                        break;
                }
            }

            #endregion

            #region 壬

            if (mainStr == "壬")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "食神";
                        break;
                    case "乙":
                        result = "傷官";
                        break;
                    case "丙":
                        result = "偏財";
                        break;
                    case "丁":
                        result = "正財";
                        break;
                    case "戊":
                        result = "七殺";
                        break;
                    case "己":
                        result = "正官";
                        break;
                    case "庚":
                        result = "偏印";
                        break;
                    case "辛":
                        result = "正印";
                        break;
                    case "壬":
                        result = "比肩";
                        break;
                    case "癸":
                        result = "劫財";
                        break;
                }
            }

            #endregion

            #region 癸

            if (mainStr == "癸")
            {
                switch (otherStr)
                {
                    case "甲":
                        result = "傷官";
                        break;
                    case "乙":
                        result = "食神";
                        break;
                    case "丙":
                        result = "正財";
                        break;
                    case "丁":
                        result = "偏財";
                        break;
                    case "戊":
                        result = "正官";
                        break;
                    case "己":
                        result = "七殺";
                        break;
                    case "庚":
                        result = "正印";
                        break;
                    case "辛":
                        result = "偏印";
                        break;
                    case "壬":
                        result = "劫財";
                        break;
                    case "癸":
                        result = "比肩";
                        break;
                }
            }

            #endregion

            #endregion

            return result;
        }

        #endregion

        #region Get Life Palace & Chinese Zodiac & Fetus

        /// <summary>
        /// 取得命宮
        /// </summary>
        /// <param name="model"></param>
        private void GetLifePalace(ref EightTextModels model)
        {
            string hmStr = " 00:00";
            int iYear = int.Parse(model.ddlYear);
            string dayStr = string.Empty, day2Str = string.Empty, dayStr2 = string.Empty, day2Str2 = string.Empty;
            Get24TB(iYear - 1, 12, ref dayStr, ref day2Str);
            Get24TB(iYear + 1, 1, ref dayStr2, ref day2Str2);
            DateTime cDate = Convert.ToDateTime(model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay);

            int iLifePalace = 0;

            switch(model.LabelE8)
            {
                case "子":
                    iLifePalace = 4;
                    break;
                case "丑":
                    iLifePalace = 3;
                    break;
                case "寅":
                    iLifePalace = 2;
                    break;
                case "卯":
                    iLifePalace = 1;
                    break;
                case "辰":
                    iLifePalace = 12;
                    break;
                case "巳":
                    iLifePalace = 11;
                    break;
                case "午":
                    iLifePalace = 10;
                    break;
                case "未":
                    iLifePalace = 9;
                    break;
                case "申":
                    iLifePalace = 8;
                    break;
                case "酉":
                    iLifePalace = 7;
                    break;
                case "戌":
                    iLifePalace = 6;
                    break;
                case "亥":
                    iLifePalace = 5;
                    break;
            }
            
            //if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_2 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_4 + hmStr))
            //{

            //}else
            if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_4 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_6 + hmStr))
            {
                iLifePalace = iLifePalace - 1;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_6 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_8 + hmStr))
            {
                iLifePalace = iLifePalace - 2;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_8 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_10 + hmStr))
            {
                iLifePalace = iLifePalace - 3;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_10 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_12 + hmStr))
            {
                iLifePalace = iLifePalace - 4;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_12 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_14 + hmStr))
            {
                iLifePalace = iLifePalace - 5;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_14 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_16 + hmStr))
            {
                iLifePalace = iLifePalace - 6;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_16 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_18 + hmStr))
            {
                iLifePalace = iLifePalace - 7;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_18 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_20 + hmStr))
            {
                iLifePalace = iLifePalace - 8;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_20 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_22 + hmStr))
            {
                iLifePalace = iLifePalace - 9;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_22 + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_24 + hmStr))
            {
                iLifePalace = iLifePalace - 10;
            }
            else if (Convert.ToDateTime((iYear - 1).ToString() + "/" + day2Str + hmStr) <= cDate && cDate < Convert.ToDateTime(model.ddlYear + "/" + model.Label24_1 + hmStr))
            {
                iLifePalace = iLifePalace - 11;
            }
            else if (Convert.ToDateTime(model.ddlYear + "/" + model.Label24_24 + hmStr) <= cDate && cDate < Convert.ToDateTime((iYear + 1).ToString() + "/" + day2Str2 + hmStr))
            {
                iLifePalace = iLifePalace - 11;
            }

            if (iLifePalace < 0)
                iLifePalace = iLifePalace + 12;

            model.LabelLifePalaceD = GetD(iLifePalace.ToString());
        }

        /// <summary>
        /// 取得生肖
        /// </summary>
        /// <param name="dStr"></param>
        /// <returns></returns>
        private string GetChineseZodiac(string dStr)
        {
            string result = string.Empty;

            switch (dStr)
            {
                case "子":
                    result = "鼠";
                    break;
                case "丑":
                    result = "牛";
                    break;
                case "寅":
                    result = "虎";
                    break;
                case "卯":
                    result = "兔";
                    break;
                case "辰":
                    result = "龍";
                    break;
                case "巳":
                    result = "蛇";
                    break;
                case "午":
                    result = "馬";
                    break;
                case "未":
                    result = "羊";
                    break;
                case "申":
                    result = "猴";
                    break;
                case "酉":
                    result = "雞";
                    break;
                case "戌":
                    result = "狗";
                    break;
                case "亥":
                    result = "豬";
                    break;
            }

            return result;
        }

        /// <summary>
        /// 取得胎元
        /// </summary>
        /// <param name="model"></param>
        private void GetFetus(ref EightTextModels model)
        {
            int iMonthT = GetTNum(model.LabelE3);

            if (iMonthT == 10)
                iMonthT = 0;

            iMonthT = iMonthT + 1;

            int iMonthD = GetDNum(model.LabelE4);

            if (iMonthD == 12)
                iMonthD = 0;

            iMonthD = iMonthD + 3;

            model.LabelFetusT = GetT(iMonthT.ToString());
            model.LabelFetusD = GetD(iMonthD.ToString());
        }

        #endregion

        #region Get ConstellationName

        /// <summary>
        /// 計算指定日期的星座序號
        /// </summary>
        /// <returns></returns>
        public int GetConstellation(EightTextModels model)
        {
            int Y, M, D;
            Y = int.Parse(model.ddlYear);
            M = int.Parse(model.ddlMonth);
            D = int.Parse(model.ddlDay);
            Y = M * 100 + D;
            if (((Y >= 321) && (Y <= 419))) { return 0; }
            else if ((Y >= 420) && (Y <= 520)) { return 1; }
            else if ((Y >= 521) && (Y <= 620)) { return 2; }
            else if ((Y >= 621) && (Y <= 722)) { return 3; }
            else if ((Y >= 723) && (Y <= 822)) { return 4; }
            else if ((Y >= 823) && (Y <= 922)) { return 5; }
            else if ((Y >= 923) && (Y <= 1022)) { return 6; }
            else if ((Y >= 1023) && (Y <= 1121)) { return 7; }
            else if ((Y >= 1122) && (Y <= 1221)) { return 8; }
            else if ((Y >= 1222) || (Y <= 119)) { return 9; }
            else if ((Y >= 120) && (Y <= 218)) { return 10; }
            else if ((Y >= 219) && (Y <= 320)) { return 11; }
            else { return -1; };
        }

        /// <summary>
        /// 計算指定日期的星座名稱
        /// </summary>
        /// <returns></returns>
        public string GetConstellationName(EightTextModels model)
        {
            int Constellation;
            Constellation = GetConstellation(model);
            if ((Constellation >= 0) && (Constellation <= 11))
            { return ConstellationName[Constellation]; }
            else
            { return ""; };
        }

        #endregion

        #region Get Shen Sha

        /// <summary>
        /// 取得流年神煞
        /// </summary>
        /// <param name="model"></param>
        private void GetFleetingShenSha(ref EightTextModels model)
        {
            int num = DateTime.Now.Year % 12;
            string fleetingD = GetYearD(num.ToString());

            switch (model.LabelE2) //生年
            {
                case "子":
                    #region 子
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                        case "卯":
                            model.LabelFleetingGood = "太陰<br/>紅鸞";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "辰":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>披頭";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>天哭";
                            break;
                        case "未":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                        case "酉":
                            model.LabelFleetingGood = "福星<br/>天喜";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>血刃";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                    }
                    #endregion
                    break;
                case "丑":
                    #region 丑
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "丑":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "寅":
                            model.LabelFleetingGood = "太陽<br/>紅鸞";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門<br/>披頭";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>天哭";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "未":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "申":
                            model.LabelFleetingGood = "龍德<br/>天喜";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "酉":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>血刃";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                    }
                    #endregion
                    break;
                case "寅":
                    #region 寅
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "紅鸞";
                            model.LabelFleetingBad = "病符";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>披頭";
                            break;
                        case "卯":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "辰":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門<br/>天哭";
                            break;
                        case "巳":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "未":
                            model.LabelFleetingGood = "天喜";
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "申":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>血刃";
                            break;
                        case "酉":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "戌":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                        case "亥":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                    }
                    #endregion
                    break;
                case "卯":
                    #region 卯
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = "福星<br/>紅鸞";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "丑":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>披頭";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>天哭";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                        case "午":
                            model.LabelFleetingGood = "太陰<br/>天喜";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "未":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>血刃";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                    }
                    #endregion
                    break;
                case "辰":
                    #region 辰
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>披頭";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>天哭";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "辰":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "巳":
                            model.LabelFleetingGood = "太陽<br/>天喜";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "午":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "喪門<br/>血刃";
                            break;
                        case "未":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "戌":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "亥":
                            model.LabelFleetingGood = "龍德<br/>紅鸞";
                            model.LabelFleetingBad = "天厄";
                            break;
                    }
                    #endregion
                    break;
                case "巳":
                    #region 巳
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "丑":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>天哭";
                            break;
                        case "寅":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "天喜";
                            model.LabelFleetingBad = "病符";
                            break;
                        case "巳":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>血刃";
                            break;
                        case "午":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "未":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                        case "申":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "紅鸞";
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>披頭";
                            break;
                    }
                    #endregion
                    break;
                case "午":
                    #region 午
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>天哭";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                        case "卯":
                            model.LabelFleetingGood = "福星<br/>天喜";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>血刃";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "未":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                        case "酉":
                            model.LabelFleetingGood = "太陰<br/>紅鸞";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "戌":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>披頭";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                    }
                    #endregion
                    break;
                case "未":
                    #region 未
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "丑":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "寅":
                            model.LabelFleetingGood = "龍德<br/>天喜";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "卯":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>血刃";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "未":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "申":
                            model.LabelFleetingGood = "太陽<br/>紅鸞";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門<br/>披頭";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>天哭";
                            break;
                    }
                    #endregion
                    break;
                case "申":
                    #region 申
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "天喜";
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "寅":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>血刃";
                            break;
                        case "卯":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "辰":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                        case "巳":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                        case "未":
                            model.LabelFleetingGood = "紅鸞";
                            model.LabelFleetingBad = "病符";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>披頭";
                            break;
                        case "酉":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "戌":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門<br/>天哭";
                            break;
                        case "亥":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                    }
                    #endregion
                    break;
                case "酉":
                    #region 酉
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = "太陰<br/>天喜";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "五鬼<br/>官符<br/>血刃";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉";
                            break;
                        case "午":
                            model.LabelFleetingGood = "福星<br/>紅鸞";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "未":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>披頭";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>天哭";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "亥":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                    }
                    #endregion
                    break;
                case "戌":
                    #region 戌
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "喪門<br/>血刃";
                            break;
                        case "丑":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "寅":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "辰":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗";
                            break;
                        case "巳":
                            model.LabelFleetingGood = "龍德<br/>紅鸞";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "午":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>披頭";
                            break;
                        case "未":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "申":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客<br/>天哭";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "病符";
                            break;
                        case "戌":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "太歲<br/>劍鋒";
                            break;
                        case "亥":
                            model.LabelFleetingGood = "太陽<br/>天喜";
                            model.LabelFleetingBad = "天空";
                            break;
                    }
                    #endregion
                    break;
                case "亥":
                    #region 亥
                    switch (fleetingD)
                    {
                        case "子":
                            model.LabelFleetingGood = "太陽";
                            model.LabelFleetingBad = "天空";
                            break;
                        case "丑":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "喪門";
                            break;
                        case "寅":
                            model.LabelFleetingGood = "太陰";
                            model.LabelFleetingBad = "勾神";
                            break;
                        case "卯":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "五鬼<br/>官符";
                            break;
                        case "辰":
                            model.LabelFleetingGood = "紅鸞";
                            model.LabelFleetingBad = "死符<br/>小耗";
                            break;
                        case "巳":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "歲破<br/>大耗<br/>披頭";
                            break;
                        case "午":
                            model.LabelFleetingGood = "龍德";
                            model.LabelFleetingBad = "天厄";
                            break;
                        case "未":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "白虎<br/>飛廉<br/>天哭";
                            break;
                        case "申":
                            model.LabelFleetingGood = "福星";
                            model.LabelFleetingBad = "卷舌";
                            break;
                        case "酉":
                            model.LabelFleetingGood = string.Empty;
                            model.LabelFleetingBad = "天狗<br/>吊客";
                            break;
                        case "戌":
                            model.LabelFleetingGood = "天喜";
                            model.LabelFleetingBad = "病符";
                            break;
                        case "亥":
                            model.LabelFleetingGood = "解神";
                            model.LabelFleetingBad = "太歲<br/>劍鋒<br/>血刃";
                            break;
                    }
                    #endregion
                    break;
            }
        }

        /// <summary>
        /// 取得流月神煞
        /// </summary>
        /// <param name="model"></param>
        private void GetFlowMonthShenSha(ref EightTextModels model)
        {
            //int num = DateTime.Now.Year % 12;
            string fleeting = !string.IsNullOrEmpty(model.ddlFleeting) ? model.ddlFleeting : DateTime.Now.Year.ToString();
            int num = int.Parse(fleeting) % 12;
            string fleetingD = GetYearD(num.ToString());

            switch (fleetingD)
            {
                case "子":
                    #region 子

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "將星";
                            model.LabelFlowMonthBad1 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood2 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood4 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood5 = "三台";
                            model.LabelFlowMonthBad5 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood6 = "月德";
                            model.LabelFlowMonthBad6 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad8 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood10 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad10 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood11 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad11 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "亡神<br/>病殺<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood3 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood4 = "三台";
                            model.LabelFlowMonthBad4 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood5 = "月德";
                            model.LabelFlowMonthBad5 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad7 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood9 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad9 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood10 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad10 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "將星";
                            model.LabelFlowMonthBad12 = "劍鋒<br/>太歲<br/>伏尸";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood2 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood3 = "三台";
                            model.LabelFlowMonthBad3 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood4 = "月德";
                            model.LabelFlowMonthBad4 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad6 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood8 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad8 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood9 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad9 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "將星";
                            model.LabelFlowMonthBad11 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood12 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰氣<br/>天空<br/>晦氣";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood2 = "三台";
                            model.LabelFlowMonthBad2 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood3 = "月德";
                            model.LabelFlowMonthBad3 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad5 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood7 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad7 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood8 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad8 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "將星";
                            model.LabelFlowMonthBad10 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood11 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "孤神<br/>喪門<br/>地喪";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "三台";
                            model.LabelFlowMonthBad1 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood2 = "月德";
                            model.LabelFlowMonthBad2 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad4 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood6 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad6 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood7 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad7 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "將星";
                            model.LabelFlowMonthBad9 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood10 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood12 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "月德";
                            model.LabelFlowMonthBad1 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad3 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood5 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad5 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood6 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad6 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "將星";
                            model.LabelFlowMonthBad8 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood9 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood11 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood12 = "三台";
                            model.LabelFlowMonthBad12 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad2 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood4 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad4 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood5 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad5 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "將星";
                            model.LabelFlowMonthBad7 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood8 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood10 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood11 = "三台";
                            model.LabelFlowMonthBad11 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood12 = "月德";
                            model.LabelFlowMonthBad12 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad1 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood3 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad3 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood4 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad4 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "將星";
                            model.LabelFlowMonthBad6 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood7 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood9 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood10 = "三台";
                            model.LabelFlowMonthBad10 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood11 = "月德";
                            model.LabelFlowMonthBad11 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood2 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad2 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood3 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad3 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "將星";
                            model.LabelFlowMonthBad5 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood6 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood8 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood9 = "三台";
                            model.LabelFlowMonthBad9 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood10 = "月德";
                            model.LabelFlowMonthBad10 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad12 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad1 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood2 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad2 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "將星";
                            model.LabelFlowMonthBad4 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood5 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood7 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood8 = "三台";
                            model.LabelFlowMonthBad8 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood9 = "月德";
                            model.LabelFlowMonthBad9 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad11 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad1 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "將星";
                            model.LabelFlowMonthBad3 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood4 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood6 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood7 = "三台";
                            model.LabelFlowMonthBad7 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood8 = "月德";
                            model.LabelFlowMonthBad8 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad10 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood12 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad12 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            #endregion
                            break;
                        case "亥":
                            #region 戌
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "亡神<br/>病殺<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "將星";
                            model.LabelFlowMonthBad2 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood3 = "玉堂<br/>歲合<br/>太陽<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰氣<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood5 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "貫索<br/>六害<br/>勾神<br/>卒暴";
                            model.LabelFlowMonthGood6 = "三台";
                            model.LabelFlowMonthBad6 = "披頭<br/>五鬼<br/>飛符<br/>官符<br/>華蓋<br/>黃旛";
                            model.LabelFlowMonthGood7 = "月德";
                            model.LabelFlowMonthBad7 = "劫殺<br/>的殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "大耗<br/>災殺<br/>闌干<br/>天哭<br/>歲破<br/>病符<br/>囚獄";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德<br/>地解";
                            model.LabelFlowMonthBad9 = "暴敗<br/>天殺<br/>歲殺<br/>天厄";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "地殺<br/>白虎<br/>飛廉<br/>大殺<br/>指背";
                            model.LabelFlowMonthGood11 = "天德<br/>天喜<br/>福德<br/>福星";
                            model.LabelFlowMonthBad11 = "年殺<br/>卷舌<br/>披麻<br/>咸池";
                            model.LabelFlowMonthGood12 = "解神<br/>天解<br/>八座";
                            model.LabelFlowMonthBad12 = "寡宿<br/>天狗<br/>豹尾<br/>血刃<br/>吊客<br/>月殺<br/>吞陷<br/>浮沉";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "丑":
                    #region 丑

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "子";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad1 = "六害<br/>病符";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood5 = "太陰";
                            model.LabelFlowMonthBad5 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood6 = "三台";
                            model.LabelFlowMonthBad6 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood7 = "月德";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空<br/>地解";
                            model.LabelFlowMonthBad8 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad9 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad10 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "吊客<br/>天狗";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood4 = "太陰";
                            model.LabelFlowMonthBad4 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood5 = "三台";
                            model.LabelFlowMonthBad5 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood6 = "月德";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空<br/>地解";
                            model.LabelFlowMonthBad7 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad8 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad9 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood12 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad12 = "六害<br/>病符";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood3 = "太陰";
                            model.LabelFlowMonthBad3 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood4 = "三台";
                            model.LabelFlowMonthBad4 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood5 = "月德";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空<br/>地解";
                            model.LabelFlowMonthBad6 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad7 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad8 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood11 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad11 = "六害<br/>病符";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood2 = "太陰";
                            model.LabelFlowMonthBad2 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood3 = "三台";
                            model.LabelFlowMonthBad3 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood4 = "月德";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空<br/>地解";
                            model.LabelFlowMonthBad5 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad6 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad7 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood10 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad10 = "六害<br/>病符";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "太陰";
                            model.LabelFlowMonthBad1 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood2 = "三台";
                            model.LabelFlowMonthBad2 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood3 = "月德";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空<br/>地解";
                            model.LabelFlowMonthBad4 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad5 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad6 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood9 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad9 = "六害<br/>病符";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "三台";
                            model.LabelFlowMonthBad1 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood2 = "月德";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空<br/>地解";
                            model.LabelFlowMonthBad3 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad4 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad5 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood8 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad8 = "六害<br/>病符";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood12 = "太陰";
                            model.LabelFlowMonthBad12 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "月德";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空<br/>地解";
                            model.LabelFlowMonthBad2 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad3 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad4 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood7 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad7 = "六害<br/>病符";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood11 = "太陰";
                            model.LabelFlowMonthBad11 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood12 = "三台";
                            model.LabelFlowMonthBad12 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "月空<br/>地解";
                            model.LabelFlowMonthBad1 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad2 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad3 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood6 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad6 = "六害<br/>病符";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood10 = "太陰";
                            model.LabelFlowMonthBad10 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood11 = "三台";
                            model.LabelFlowMonthBad11 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood12 = "月德";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad1 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad2 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood5 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad5 = "六害<br/>病符";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood9 = "太陰";
                            model.LabelFlowMonthBad9 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood10 = "三台";
                            model.LabelFlowMonthBad10 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood11 = "月德";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空<br/>地解";
                            model.LabelFlowMonthBad12 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad1 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood4 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad4 = "六害<br/>病符";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood8 = "太陰";
                            model.LabelFlowMonthBad8 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood9 = "三台";
                            model.LabelFlowMonthBad9 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood10 = "月德";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空<br/>地解";
                            model.LabelFlowMonthBad11 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad12 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood3 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad3 = "六害<br/>病符";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood7 = "太陰";
                            model.LabelFlowMonthBad7 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood8 = "三台";
                            model.LabelFlowMonthBad8 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood9 = "月德";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空<br/>地解";
                            model.LabelFlowMonthBad10 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad11 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad12 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "吊客<br/>天狗";
                            model.LabelFlowMonthGood2 = "玉堂<br/>陌越<br/>歲合";
                            model.LabelFlowMonthBad2 = "六害<br/>病符";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "劍鋒<br/>的殺<br/>太歲<br/>黃旛<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "孤神<br/>劫殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood6 = "太陰";
                            model.LabelFlowMonthBad6 = "卒暴<br/>歲破<br/>天殺<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood7 = "三台";
                            model.LabelFlowMonthBad7 = "五鬼<br/>地殺<br/>官符<br/>飛符<br/>天災<br/>指背";
                            model.LabelFlowMonthGood8 = "月德";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空<br/>地解";
                            model.LabelFlowMonthBad9 = "月殺<br/>歲破<br/>破碎<br/>闌干<br/>豹尾<br/>大耗";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad10 = "亡神<br/>天厄<br/>暴敗<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad11 = "浮沉<br/>血刃<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>寡宿<br/>卷舌<br/>披麻";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "寅":
                    #region 寅

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood2 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood4 = "太陽";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood6 = "太陰";
                            model.LabelFlowMonthBad6 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "三台<br/>將星";
                            model.LabelFlowMonthBad7 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood8 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad9 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad10 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood12 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad12 = "披麻<br/>卷舌<br/>劫殺";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood3 = "太陽";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood5 = "太陰";
                            model.LabelFlowMonthBad5 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "三台<br/>將星";
                            model.LabelFlowMonthBad6 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood7 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad8 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad9 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood11 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad11 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood2 = "太陽";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood4 = "太陰";
                            model.LabelFlowMonthBad4 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "三台<br/>將星";
                            model.LabelFlowMonthBad5 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood6 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad7 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad8 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood10 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad10 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood12 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "太陽";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood3 = "太陰";
                            model.LabelFlowMonthBad3 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "三台<br/>將星";
                            model.LabelFlowMonthBad4 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood5 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad6 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad7 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood9 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad9 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood11 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood2 = "太陰";
                            model.LabelFlowMonthBad2 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "三台<br/>將星";
                            model.LabelFlowMonthBad3 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood4 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad5 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad6 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood8 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad8 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood10 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood12 = "太陽";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "太陰";
                            model.LabelFlowMonthBad1 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "三台<br/>將星";
                            model.LabelFlowMonthBad2 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood3 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad4 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad5 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood7 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad7 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood9 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood11 = "太陽";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "三台<br/>將星";
                            model.LabelFlowMonthBad1 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood2 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad3 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad4 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood6 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad6 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood8 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood10 = "太陽";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood12 = "太陰";
                            model.LabelFlowMonthBad12 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad2 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad3 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood5 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad5 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood7 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood9 = "太陽";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood11 = "太陰";
                            model.LabelFlowMonthBad11 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "三台<br/>將星";
                            model.LabelFlowMonthBad12 = "飛符<br/>官符<br/>五鬼";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad1 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad2 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood4 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad4 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood6 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood8 = "太陽";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood10 = "太陰";
                            model.LabelFlowMonthBad10 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "三台<br/>將星";
                            model.LabelFlowMonthBad11 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood12 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "死符<br/>小耗";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad1 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood3 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad3 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood5 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood7 = "太陽";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood9 = "太陰";
                            model.LabelFlowMonthBad9 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "三台<br/>將星";
                            model.LabelFlowMonthBad10 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood11 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad12 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood2 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad2 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood4 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood6 = "太陽";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood8 = "太陰";
                            model.LabelFlowMonthBad8 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "三台<br/>將星";
                            model.LabelFlowMonthBad9 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood10 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad11 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad12 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "玉堂<br/>天德<br/>歲合<br/>福德<br/>福星";
                            model.LabelFlowMonthBad1 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "吊客<br/>災殺<br/>天狗<br/>囚獄";
                            model.LabelFlowMonthGood3 = "陌越<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "天殺<br/>歲殺<br/>病符<br/>吞陷<br/>寡宿";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "太歲<br/>披頭<br/>劍鋒<br/>地殺<br/>伏尸<br/>指背";
                            model.LabelFlowMonthGood5 = "太陽";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "天哭<br/>月殺<br/>喪門<br/>地喪<br/>豹尾";
                            model.LabelFlowMonthGood7 = "太陰";
                            model.LabelFlowMonthBad7 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "三台<br/>將星";
                            model.LabelFlowMonthBad8 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood9 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "天解<br/>地解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad10 = "浮沉<br/>破碎<br/>碎破<br/>闌干<br/>大耗<br/>血刃";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad11 = "天厄<br/>的殺<br/>六害<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "華蓋<br/>黃旛<br/>白虎<br/>飛廉<br/>大殺";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "卯":
                    #region 卯

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "午";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "將星";
                            model.LabelFlowMonthBad4 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood7 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad7 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad8 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "地解<br/>月德";
                            model.LabelFlowMonthBad9 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood10 = "月空<br/>地解";
                            model.LabelFlowMonthBad10 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood11 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad11 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "將星";
                            model.LabelFlowMonthBad3 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood6 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad6 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad7 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "地解<br/>月德";
                            model.LabelFlowMonthBad8 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood9 = "月空<br/>地解";
                            model.LabelFlowMonthBad9 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood10 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad10 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "將星";
                            model.LabelFlowMonthBad2 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood5 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad5 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad6 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "地解<br/>月德";
                            model.LabelFlowMonthBad7 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood8 = "月空<br/>地解";
                            model.LabelFlowMonthBad8 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood9 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad9 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "將星";
                            model.LabelFlowMonthBad1 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood4 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad4 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad5 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "地解<br/>月德";
                            model.LabelFlowMonthBad6 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood7 = "月空<br/>地解";
                            model.LabelFlowMonthBad7 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood8 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad8 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "病符<br/>亡神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood3 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad3 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad4 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "地解<br/>月德";
                            model.LabelFlowMonthBad5 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood6 = "月空<br/>地解";
                            model.LabelFlowMonthBad6 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood7 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad7 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "將星";
                            model.LabelFlowMonthBad12 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood2 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad2 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad3 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "地解<br/>月德";
                            model.LabelFlowMonthBad4 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood5 = "月空<br/>地解";
                            model.LabelFlowMonthBad5 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood6 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad6 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "將星";
                            model.LabelFlowMonthBad11 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>天空<br/>晦氣";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad1 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad2 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "地解<br/>月德";
                            model.LabelFlowMonthBad3 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood4 = "月空<br/>地解";
                            model.LabelFlowMonthBad4 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood5 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad5 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "將星";
                            model.LabelFlowMonthBad10 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad1 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "地解<br/>月德";
                            model.LabelFlowMonthBad2 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood3 = "月空<br/>地解";
                            model.LabelFlowMonthBad3 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood4 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad4 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "將星";
                            model.LabelFlowMonthBad9 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood12 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad12 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "地解<br/>月德";
                            model.LabelFlowMonthBad1 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood2 = "月空<br/>地解";
                            model.LabelFlowMonthBad2 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood3 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad3 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "將星";
                            model.LabelFlowMonthBad8 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood11 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad11 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad12 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "月空<br/>地解";
                            model.LabelFlowMonthBad1 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood2 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad2 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "將星";
                            model.LabelFlowMonthBad7 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood10 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad10 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad11 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "地解<br/>月德";
                            model.LabelFlowMonthBad12 = "死符<br/>小耗<br/>劫殺";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad1 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "將星";
                            model.LabelFlowMonthBad6 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood9 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad9 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad10 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "地解<br/>月德";
                            model.LabelFlowMonthBad11 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood12 = "月空<br/>地解";
                            model.LabelFlowMonthBad12 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>紅鸞<br/>福星";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "寡宿<br/>豹尾<br/>月殺<br/>吊客<br/>披頭<br/>天狗";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "病符<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "將星";
                            model.LabelFlowMonthBad5 = "天哭<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陰<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>天空<br/>晦氣";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "孤神<br/>兇殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood8 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad8 = "勾神<br/>六害<br/>貫索<br/>卒暴";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad9 = "血刃<br/>浮沉<br/>飛符<br/>官符<br/>五鬼<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "地解<br/>月德";
                            model.LabelFlowMonthBad10 = "死符<br/>小耗<br/>劫殺";
                            model.LabelFlowMonthGood11 = "月空<br/>地解";
                            model.LabelFlowMonthBad11 = "破碎<br/>災殺<br/>歲破<br/>大耗<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood12 = "龍德<br/>紫微<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad12 = "天殺<br/>天厄<br/>歲殺<br/>吞陷<br/>暴敗";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "辰":
                    #region 辰

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "將星";
                            model.LabelFlowMonthBad1 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "病符<br/>六害";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad6 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad7 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood8 = "太陰";
                            model.LabelFlowMonthBad8 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood9 = "三台";
                            model.LabelFlowMonthBad9 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood10 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood12 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "病符<br/>六害";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad5 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad6 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood7 = "太陰";
                            model.LabelFlowMonthBad7 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood8 = "三台";
                            model.LabelFlowMonthBad8 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood9 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood11 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "將星";
                            model.LabelFlowMonthBad12 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "病符<br/>六害";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad4 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad5 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood6 = "太陰";
                            model.LabelFlowMonthBad6 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood7 = "三台";
                            model.LabelFlowMonthBad7 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood8 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood10 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "將星";
                            model.LabelFlowMonthBad11 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "病符<br/>六害";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad3 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad4 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood5 = "太陰";
                            model.LabelFlowMonthBad5 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood6 = "三台";
                            model.LabelFlowMonthBad6 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood7 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood9 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "將星";
                            model.LabelFlowMonthBad10 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "天哭<br/>吊客<br/>天狗";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad2 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad3 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood4 = "太陰";
                            model.LabelFlowMonthBad4 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood5 = "三台";
                            model.LabelFlowMonthBad5 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood6 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood8 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "將星";
                            model.LabelFlowMonthBad9 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "病符<br/>六害";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad1 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad2 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood3 = "太陰";
                            model.LabelFlowMonthBad3 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood4 = "三台";
                            model.LabelFlowMonthBad4 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood5 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood7 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "將星";
                            model.LabelFlowMonthBad8 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "病符<br/>六害";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad1 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood2 = "太陰";
                            model.LabelFlowMonthBad2 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood3 = "三台";
                            model.LabelFlowMonthBad3 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood4 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood6 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "將星";
                            model.LabelFlowMonthBad7 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "病符<br/>六害";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad12 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "太陰";
                            model.LabelFlowMonthBad1 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood2 = "三台";
                            model.LabelFlowMonthBad2 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood3 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood5 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "將星";
                            model.LabelFlowMonthBad6 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "病符<br/>六害";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad11 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad12 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "三台";
                            model.LabelFlowMonthBad1 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood2 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood4 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "將星";
                            model.LabelFlowMonthBad5 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "病符<br/>六害";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad10 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad11 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood12 = "太陰";
                            model.LabelFlowMonthBad12 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood3 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "將星";
                            model.LabelFlowMonthBad4 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "病符<br/>六害";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad9 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad10 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood11 = "太陰";
                            model.LabelFlowMonthBad11 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood12 = "三台";
                            model.LabelFlowMonthBad12 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood2 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "將星";
                            model.LabelFlowMonthBad3 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "病符<br/>六害";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad8 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad9 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood10 = "太陰";
                            model.LabelFlowMonthBad10 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood11 = "三台";
                            model.LabelFlowMonthBad11 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood12 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "龍德<br/>紫微<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "將星";
                            model.LabelFlowMonthBad2 = "披頭<br/>白虎<br/>飛廉<br/>大殺";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "寡宿<br/>的殺<br/>陰殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "天哭<br/>吊客<br/>天狗";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "病符<br/>六害";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "吞陷<br/>黃旛<br/>華蓋<br/>太歲<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad7 = "劫殺<br/>天空<br/>孤神<br/>晦氣";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad8 = "囚獄<br/>喪門<br/>災殺<br/>地喪<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood9 = "太陰";
                            model.LabelFlowMonthBad9 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood10 = "三台";
                            model.LabelFlowMonthBad10 = "飛符<br/>官符<br/>地殺<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood11 = "歲合<br/>月德<br/>玉堂<br/>地解";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "破碎<br/>月殺<br/>歲破<br/>豹尾<br/>闌干<br/>大耗";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "巳":
                    #region 巳

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "子";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad1 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad3 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood5 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad5 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad6 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood7 = "太陽";
                            model.LabelFlowMonthBad7 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood9 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad9 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad10 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood11 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad12 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad2 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood4 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad4 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad5 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood6 = "太陽";
                            model.LabelFlowMonthBad6 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood8 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad8 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad9 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood10 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad11 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood12 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad12 = "六害<br/>天厄<br/>暴敗";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad1 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood3 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad3 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad4 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood5 = "太陽";
                            model.LabelFlowMonthBad5 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood7 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad7 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad8 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood9 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad10 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood11 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad11 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood2 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad2 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad3 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood4 = "太陽";
                            model.LabelFlowMonthBad4 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood6 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad6 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad7 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood8 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad9 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood10 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad10 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad12 = "卷舌<br/>劫殺<br/>披麻";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad1 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad2 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood3 = "太陽";
                            model.LabelFlowMonthBad3 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood5 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad5 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad6 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood7 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad8 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood9 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad9 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad11 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad1 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood2 = "太陽";
                            model.LabelFlowMonthBad2 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood4 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad4 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad5 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood6 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad7 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood8 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad8 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad10 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood12 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad12 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "太陽";
                            model.LabelFlowMonthBad1 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood3 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad3 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad4 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood5 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad6 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood7 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad7 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad9 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood11 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad11 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad12 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood2 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad2 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad3 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood4 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad5 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood6 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad6 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad8 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood10 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad10 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad11 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood12 = "太陽";
                            model.LabelFlowMonthBad12 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad1 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad2 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood3 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad4 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood5 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad5 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad7 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood9 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad9 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad10 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood11 = "太陽";
                            model.LabelFlowMonthBad11 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad1 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood2 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad3 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood4 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad4 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad6 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood8 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad8 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad9 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood10 = "太陽";
                            model.LabelFlowMonthBad10 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood12 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad12 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad2 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood3 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad3 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad5 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood7 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad7 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad8 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood9 = "太陽";
                            model.LabelFlowMonthBad9 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood11 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad11 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad12 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad1 = "披頭<br/>破碎<br/>歲破<br/>闌干<br/>大耗";
                            model.LabelFlowMonthGood2 = "玉堂<br/>紫微<br/>龍德";
                            model.LabelFlowMonthBad2 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "飛廉<br/>天哭<br/>白虎<br/>大殺<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad4 = "卷舌<br/>劫殺<br/>披麻";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "天狗<br/>災殺<br/>吊客<br/>吞陷<br/>囚獄";
                            model.LabelFlowMonthGood6 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad6 = "寡宿<br/>歲殺<br/>天殺<br/>病符";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad7 = "伏尸<br/>指背<br/>血刃<br/>太歲<br/>浮沉<br/>地殺<br/>劍鋒";
                            model.LabelFlowMonthGood8 = "太陽";
                            model.LabelFlowMonthBad8 = "天空<br/>年殺<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "豹尾<br/>月殺<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood10 = "太陰<br/>歲合";
                            model.LabelFlowMonthBad10 = "卒暴<br/>孤神<br/>亡神<br/>貫索<br/>勾神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "三台<br/>將星<br/>地解";
                            model.LabelFlowMonthBad11 = "飛符<br/>官符<br/>的殺<br/>五鬼";
                            model.LabelFlowMonthGood12 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "午":
                    #region 午

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad2 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad5 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "將星";
                            model.LabelFlowMonthBad7 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood10 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood11 = "三台<br/>地解";
                            model.LabelFlowMonthBad11 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood12 = "月德";
                            model.LabelFlowMonthBad12 = "劫殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad1 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad4 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "將星";
                            model.LabelFlowMonthBad6 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood9 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood10 = "三台<br/>地解";
                            model.LabelFlowMonthBad10 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood11 = "月德";
                            model.LabelFlowMonthBad11 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad3 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "將星";
                            model.LabelFlowMonthBad5 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood8 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood9 = "三台<br/>地解";
                            model.LabelFlowMonthBad9 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood10 = "月德";
                            model.LabelFlowMonthBad10 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad12 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad2 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "將星";
                            model.LabelFlowMonthBad4 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood7 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood8 = "三台<br/>地解";
                            model.LabelFlowMonthBad8 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood9 = "月德";
                            model.LabelFlowMonthBad9 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad11 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad1 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "將星";
                            model.LabelFlowMonthBad3 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood6 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood7 = "三台<br/>地解";
                            model.LabelFlowMonthBad7 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood8 = "月德";
                            model.LabelFlowMonthBad8 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad10 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "將星";
                            model.LabelFlowMonthBad2 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood5 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood6 = "三台<br/>地解";
                            model.LabelFlowMonthBad6 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood7 = "月德";
                            model.LabelFlowMonthBad7 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad9 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad12 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "將星";
                            model.LabelFlowMonthBad1 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood4 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood5 = "三台<br/>地解";
                            model.LabelFlowMonthBad5 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood6 = "月德";
                            model.LabelFlowMonthBad6 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad8 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad11 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood3 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood4 = "三台<br/>地解";
                            model.LabelFlowMonthBad4 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood5 = "月德";
                            model.LabelFlowMonthBad5 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad7 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad10 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "將星";
                            model.LabelFlowMonthBad12 = "劍鋒<br/>太歲<br/>伏尸";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood2 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood3 = "三台<br/>地解";
                            model.LabelFlowMonthBad3 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood4 = "月德";
                            model.LabelFlowMonthBad4 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad6 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad9 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "將星";
                            model.LabelFlowMonthBad11 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "天空<br/>陰殺<br/>晦氣";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood2 = "三台<br/>地解";
                            model.LabelFlowMonthBad2 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood3 = "月德";
                            model.LabelFlowMonthBad3 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad5 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad8 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "將星";
                            model.LabelFlowMonthBad10 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "孤神<br/>喪門<br/>地喪";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "三台<br/>地解";
                            model.LabelFlowMonthBad1 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            model.LabelFlowMonthGood2 = "月德";
                            model.LabelFlowMonthBad2 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad4 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad7 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "將星";
                            model.LabelFlowMonthBad9 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood12 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "月德";
                            model.LabelFlowMonthBad1 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "破碎<br/>災殺<br/>歲破<br/>天哭<br/>闌干<br/>大耗<br/>囚獄";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad3 = "暴敗<br/>天厄<br/>天殺<br/>歲殺";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "指背<br/>地殺<br/>白虎<br/>飛廉<br/>吞陷<br/>大殺";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>天喜";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>三台";
                            model.LabelFlowMonthBad6 = "豹尾<br/>寡宿<br/>血刃<br/>吊客<br/>浮沉<br/>天狗<br/>月殺";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "亡神<br/>的殺<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "將星";
                            model.LabelFlowMonthBad8 = "劍鋒<br/>太歲<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陽<br/>玉堂<br/>歲合<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "天空<br/>陰殺<br/>晦氣";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood11 = "太陰<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "卒暴<br/>貫索<br/>勾神<br/>六害";
                            model.LabelFlowMonthGood12 = "三台<br/>地解";
                            model.LabelFlowMonthBad12 = "五鬼<br/>喪符<br/>官符<br/>黃旛<br/>華蓋<br/>披頭";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "未":
                    #region 未

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "子";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "月德";
                            model.LabelFlowMonthBad1 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad3 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad4 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood7 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad7 = "病符<br/>六害";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood11 = "太陰<br/>地解";
                            model.LabelFlowMonthBad11 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood12 = "三台";
                            model.LabelFlowMonthBad12 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad2 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad3 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood6 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad6 = "病符<br/>六害";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood10 = "太陰<br/>地解";
                            model.LabelFlowMonthBad10 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood11 = "三台";
                            model.LabelFlowMonthBad11 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood12 = "月德";
                            model.LabelFlowMonthBad12 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad1 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad2 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood5 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad5 = "病符<br/>六害";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood9 = "太陰<br/>地解";
                            model.LabelFlowMonthBad9 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood10 = "三台";
                            model.LabelFlowMonthBad10 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood11 = "月德";
                            model.LabelFlowMonthBad11 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad1 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood4 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad4 = "病符<br/>六害";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood8 = "太陰<br/>地解";
                            model.LabelFlowMonthBad8 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood9 = "三台";
                            model.LabelFlowMonthBad9 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood10 = "月德";
                            model.LabelFlowMonthBad10 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad12 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood3 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad3 = "病符<br/>六害";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood7 = "太陰<br/>地解";
                            model.LabelFlowMonthBad7 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood8 = "三台";
                            model.LabelFlowMonthBad8 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood9 = "月德";
                            model.LabelFlowMonthBad9 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad11 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad12 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood2 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad2 = "病符<br/>六害";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood6 = "太陰<br/>地解";
                            model.LabelFlowMonthBad6 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood7 = "三台";
                            model.LabelFlowMonthBad7 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood8 = "月德";
                            model.LabelFlowMonthBad8 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad10 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad11 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad1 = "病符<br/>六害";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood5 = "太陰<br/>地解";
                            model.LabelFlowMonthBad5 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood6 = "三台";
                            model.LabelFlowMonthBad6 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood7 = "月德";
                            model.LabelFlowMonthBad7 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad9 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad10 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "天狗<br/>吊客";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood4 = "太陰<br/>地解";
                            model.LabelFlowMonthBad4 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood5 = "三台";
                            model.LabelFlowMonthBad5 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood6 = "月德";
                            model.LabelFlowMonthBad6 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad8 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad9 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood12 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad12 = "病符<br/>六害";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood3 = "太陰<br/>地解";
                            model.LabelFlowMonthBad3 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood4 = "三台";
                            model.LabelFlowMonthBad4 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood5 = "月德";
                            model.LabelFlowMonthBad5 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad7 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad8 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood11 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad11 = "病符<br/>六害";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood2 = "太陰<br/>地解";
                            model.LabelFlowMonthBad2 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood3 = "三台";
                            model.LabelFlowMonthBad3 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood4 = "月德";
                            model.LabelFlowMonthBad4 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad6 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad7 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood10 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad10 = "病符<br/>六害";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "太陰<br/>地解";
                            model.LabelFlowMonthBad1 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood2 = "三台";
                            model.LabelFlowMonthBad2 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood3 = "月德";
                            model.LabelFlowMonthBad3 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad5 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad6 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood9 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad9 = "病符<br/>六害";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "三台";
                            model.LabelFlowMonthBad1 = "飛符<br/>地殺<br/>官符<br/>天哭<br/>五鬼<br/>指背";
                            model.LabelFlowMonthGood2 = "月德";
                            model.LabelFlowMonthBad2 = "咸池<br/>年殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "大殺<br/>闌干<br/>的殺<br/>月殺<br/>豹尾<br/>歲破<br/>破碎";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德<br/>天喜";
                            model.LabelFlowMonthBad4 = "暴敗<br/>亡神<br/>天厄<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>將星<br/>八座";
                            model.LabelFlowMonthBad5 = "飛廉<br/>太殺<br/>白虎<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>卷舌<br/>披麻<br/>寡宿";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "天狗<br/>吊客";
                            model.LabelFlowMonthGood8 = "陌越<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad8 = "病符<br/>六害";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "劍鋒<br/>伏尸<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "太陽<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "披頭<br/>災殺<br/>喪門<br/>地喪<br/>囚獄";
                            model.LabelFlowMonthGood12 = "太陰<br/>地解";
                            model.LabelFlowMonthBad12 = "卒暴<br/>天殺<br/>歲殺<br/>勾神<br/>貫索";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "申":
                    #region 申

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "三台<br/>將星";
                            model.LabelFlowMonthBad1 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood2 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad3 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad4 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad6 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood8 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad8 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陽";
                            model.LabelFlowMonthBad10 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood12 = "太陰<br/>地解";
                            model.LabelFlowMonthBad12 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad2 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad3 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad5 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood7 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad7 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陽";
                            model.LabelFlowMonthBad9 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood11 = "太陰<br/>地解";
                            model.LabelFlowMonthBad11 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "三台<br/>將星";
                            model.LabelFlowMonthBad12 = "飛符<br/>官符<br/>五鬼";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad1 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad2 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad4 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood6 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad6 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陽";
                            model.LabelFlowMonthBad8 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood10 = "太陰<br/>地解";
                            model.LabelFlowMonthBad10 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "三台<br/>將星";
                            model.LabelFlowMonthBad11 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood12 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad1 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad3 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood5 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad5 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陽";
                            model.LabelFlowMonthBad7 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood9 = "太陰<br/>地解";
                            model.LabelFlowMonthBad9 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "三台<br/>將星";
                            model.LabelFlowMonthBad10 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood11 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad12 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad2 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood4 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad4 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陽";
                            model.LabelFlowMonthBad6 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood8 = "太陰<br/>地解";
                            model.LabelFlowMonthBad8 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "三台<br/>將星";
                            model.LabelFlowMonthBad9 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood10 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad11 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad12 = "六害<br/>天厄<br/>暴敗";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad1 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood3 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad3 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陽";
                            model.LabelFlowMonthBad5 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood7 = "太陰<br/>地解";
                            model.LabelFlowMonthBad7 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "三台<br/>將星";
                            model.LabelFlowMonthBad8 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood9 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad10 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad11 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood2 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad2 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陽";
                            model.LabelFlowMonthBad4 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood6 = "太陰<br/>地解";
                            model.LabelFlowMonthBad6 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "三台<br/>將星";
                            model.LabelFlowMonthBad7 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood8 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad9 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad10 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad12 = "劫殺<br/>披麻<br/>卷舌";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad1 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陽";
                            model.LabelFlowMonthBad3 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood5 = "太陰<br/>地解";
                            model.LabelFlowMonthBad5 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "三台<br/>將星";
                            model.LabelFlowMonthBad6 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood7 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad8 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad9 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad11 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陽";
                            model.LabelFlowMonthBad2 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood4 = "太陰<br/>地解";
                            model.LabelFlowMonthBad4 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "三台<br/>將星";
                            model.LabelFlowMonthBad5 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood6 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad7 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad8 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad10 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood12 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad12 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "太陽";
                            model.LabelFlowMonthBad1 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood3 = "太陰<br/>地解";
                            model.LabelFlowMonthBad3 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "三台<br/>將星";
                            model.LabelFlowMonthBad4 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood5 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad6 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad7 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad9 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10= "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood11 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad11 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            model.LabelFlowMonthGood2 = "太陰<br/>地解";
                            model.LabelFlowMonthBad2 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "三台<br/>將星";
                            model.LabelFlowMonthBad3 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood4 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad5 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad6 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad8 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood10 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad10 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陽";
                            model.LabelFlowMonthBad12 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "太陰<br/>地解";
                            model.LabelFlowMonthBad1 = "貫索<br/>勾神<br/>亡神<br/>卒暴<br/>孤神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "三台<br/>將星";
                            model.LabelFlowMonthBad2 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood3 = "月德<br/>天喜<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>月空<br/>驛馬<br/>八座";
                            model.LabelFlowMonthBad4 = "闌干<br/>破碎<br/>歲破<br/>大耗<br/>浮沉<br/>血刃";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德";
                            model.LabelFlowMonthBad5 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "飛廉<br/>大殺<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad7 = "劫殺<br/>披麻<br/>卷舌";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "災殺<br/>天狗<br/>吊客<br/>囚獄";
                            model.LabelFlowMonthGood9 = "紅鸞<br/>陌越";
                            model.LabelFlowMonthBad9 = "歲殺<br/>病符<br/>天殺<br/>寡宿";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "劍鋒<br/>披頭<br/>太歲<<br/>地殺<br/>指背<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陽";
                            model.LabelFlowMonthBad11 = "咸池<br/>晦氣<br/>年殺<br/>天空<br/>的殺";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "豹尾<br/>月殺<br/>喪門<br/>地喪<br/>天哭<br/>吞陷";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "酉":
                    #region 酉

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "子";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad1 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad2 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood3 = "月德";
                            model.LabelFlowMonthBad3 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood5 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad5 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "將星";
                            model.LabelFlowMonthBad10 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood11 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood12 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad12 = "孤神<br/>喪門<br/>地喪";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad1 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood2 = "月德";
                            model.LabelFlowMonthBad2 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood4 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad4 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "將星";
                            model.LabelFlowMonthBad9 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood10 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood11 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad11 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood12 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad12 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "月德";
                            model.LabelFlowMonthBad1 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood3 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad3 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "將星";
                            model.LabelFlowMonthBad8 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood9 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood10 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad10 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood11 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad11 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad12 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood2 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad2 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "將星";
                            model.LabelFlowMonthBad7 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood8 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood9 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad9 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood10 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad10 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad11 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood12 = "月德";
                            model.LabelFlowMonthBad12 = "劫殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad1 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "將星";
                            model.LabelFlowMonthBad6 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood7 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood8 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad8 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood9 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad9 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad10 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood11 = "月德";
                            model.LabelFlowMonthBad11 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "將星";
                            model.LabelFlowMonthBad5 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood6 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood7 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad7 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood8 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad8 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad9 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood10 = "月德";
                            model.LabelFlowMonthBad10 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood12 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad12 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "將星";
                            model.LabelFlowMonthBad4 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood5 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood6 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad6 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood7 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad7 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad8 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood9 = "月德";
                            model.LabelFlowMonthBad9 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood11 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad11 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "將星";
                            model.LabelFlowMonthBad3 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood4 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood5 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad5 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood6 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad6 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad7 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood8 = "月德";
                            model.LabelFlowMonthBad8 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood10 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad10 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "將星";
                            model.LabelFlowMonthBad2 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood3 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood4 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad4 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood5 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad5 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad6 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood7 = "月德";
                            model.LabelFlowMonthBad7 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood9 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad9 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "將星";
                            model.LabelFlowMonthBad1 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood2 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood3 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad3 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood4 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad4 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad5 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood6 = "月德";
                            model.LabelFlowMonthBad6 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood8 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad8 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "亡神<br/>病符<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            model.LabelFlowMonthGood2 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad2 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood3 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad3 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad4 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood5 = "月德";
                            model.LabelFlowMonthBad5 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood7 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad7 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "將星";
                            model.LabelFlowMonthBad12 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "驛馬<br/>地解";
                            model.LabelFlowMonthBad1 = "孤神<br/>喪門<br/>地喪";
                            model.LabelFlowMonthGood2 = "太陰<br/>天喜";
                            model.LabelFlowMonthBad2 = "卒暴<br/>六害<br/>勾神<br/>貫索";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>三台<br/>八座";
                            model.LabelFlowMonthBad3 = "血刃<br/>五鬼<br/>飛符<br/>官符<br/>黃旛<br/>華蓋<br/>浮沉";
                            model.LabelFlowMonthGood4 = "月德";
                            model.LabelFlowMonthBad4 = "劫殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "大耗<br/>破碎<br/>歲破<br/>闌干<br/>囚獄";
                            model.LabelFlowMonthGood6 = "紫微<br/>玉堂<br/>龍德<br/>歲合";
                            model.LabelFlowMonthBad6 = "天厄<br/>天殺<br/>歲殺<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "指背<br/>飛廉<br/>白虎<br/>天殺<br/>的殺<br/>地殺";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "年殺<br/>咸池<br/>卷舌<br/>披麻";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "披頭<br/>月殺<br/>吊客<br/>豹尾<br/>天狗<br/>寡宿";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "亡神<br/>病符<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "將星";
                            model.LabelFlowMonthBad11 = "劍鋒<br/>太歲<br/>伏尸<br/>天哭";
                            model.LabelFlowMonthGood12 = "太陽<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>天空<br/>吞陷<br/>晦氣";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "戌":
                    #region 戌

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "甲":
                            model.LabelLuYuan = "寅";
                            model.LabelWenchang = "巳";
                            break;
                        case "丙":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "戊":
                            model.LabelLuYuan = "巳";
                            model.LabelWenchang = "申";
                            break;
                        case "庚":
                            model.LabelLuYuan = "申";
                            model.LabelWenchang = "亥";
                            break;
                        case "壬":
                            model.LabelLuYuan = "亥";
                            model.LabelWenchang = "寅";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad1 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood2 = "太陰";
                            model.LabelFlowMonthBad2 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood3 = "三台";
                            model.LabelFlowMonthBad3 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood4 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad4 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空";
                            model.LabelFlowMonthBad5 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood6 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad6 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "地解<br/>將星";
                            model.LabelFlowMonthBad7 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood9 = "驛馬";
                            model.LabelFlowMonthBad9 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood10 = "陌越";
                            model.LabelFlowMonthBad10 = "病符<br/>六害";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad12 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = "太陰";
                            model.LabelFlowMonthBad1 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood2 = "三台";
                            model.LabelFlowMonthBad2 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood3 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad3 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空";
                            model.LabelFlowMonthBad4 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood5 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad5 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "地解<br/>將星";
                            model.LabelFlowMonthBad6 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood8 = "驛馬";
                            model.LabelFlowMonthBad8 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood9 = "陌越";
                            model.LabelFlowMonthBad9 = "病符<br/>六害";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad11 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood12 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad12 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "三台";
                            model.LabelFlowMonthBad1 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood2 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad2 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空";
                            model.LabelFlowMonthBad3 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood4 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad4 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "地解<br/>將星";
                            model.LabelFlowMonthBad5 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood7 = "驛馬";
                            model.LabelFlowMonthBad7 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood8 = "陌越";
                            model.LabelFlowMonthBad8 = "病符<br/>六害";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad10 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood11 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad11 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood12 = "太陰";
                            model.LabelFlowMonthBad12 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad1 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空";
                            model.LabelFlowMonthBad2 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood3 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad3 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "地解<br/>將星";
                            model.LabelFlowMonthBad4 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood6 = "驛馬";
                            model.LabelFlowMonthBad6 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood7 = "陌越";
                            model.LabelFlowMonthBad7 = "病符<br/>六害";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad9 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood10 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad10 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood11 = "太陰";
                            model.LabelFlowMonthBad11 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood12 = "三台";
                            model.LabelFlowMonthBad12 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "月空";
                            model.LabelFlowMonthBad1 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood2 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad2 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "地解<br/>將星";
                            model.LabelFlowMonthBad3 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood5 = "驛馬";
                            model.LabelFlowMonthBad5 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood6 = "陌越";
                            model.LabelFlowMonthBad6 = "病符<br/>六害";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad8 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood9 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad9 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood10 = "太陰";
                            model.LabelFlowMonthBad10 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood11 = "三台";
                            model.LabelFlowMonthBad11 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood12 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad12 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad1 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "地解<br/>將星";
                            model.LabelFlowMonthBad2 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood4 = "驛馬";
                            model.LabelFlowMonthBad4 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood5 = "陌越";
                            model.LabelFlowMonthBad5 = "病符<br/>六害";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad7 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood8 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad8 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood9 = "太陰";
                            model.LabelFlowMonthBad9 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood10 = "三台";
                            model.LabelFlowMonthBad10 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood11 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad11 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空";
                            model.LabelFlowMonthBad12 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "地解<br/>將星";
                            model.LabelFlowMonthBad1 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood3 = "驛馬";
                            model.LabelFlowMonthBad3 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood4 = "陌越";
                            model.LabelFlowMonthBad4 = "病符<br/>六害";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad6 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood7 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad7 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood8 = "太陰";
                            model.LabelFlowMonthBad8 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood9 = "三台";
                            model.LabelFlowMonthBad9 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood10 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad10 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空";
                            model.LabelFlowMonthBad11 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood12 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad12 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood2 = "驛馬";
                            model.LabelFlowMonthBad2 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood3 = "陌越";
                            model.LabelFlowMonthBad3 = "病符<br/>六害";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad5 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood6 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad6 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood7 = "太陰";
                            model.LabelFlowMonthBad7 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood8 = "三台";
                            model.LabelFlowMonthBad8 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood9 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad9 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空";
                            model.LabelFlowMonthBad10 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood11 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad11 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "地解<br/>將星";
                            model.LabelFlowMonthBad12 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "驛馬";
                            model.LabelFlowMonthBad1 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood2 = "陌越";
                            model.LabelFlowMonthBad2 = "病符<br/>六害";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad4 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood5 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad5 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood6 = "太陰";
                            model.LabelFlowMonthBad6 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood7 = "三台";
                            model.LabelFlowMonthBad7 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood8 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad8 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空";
                            model.LabelFlowMonthBad9 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood10 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad10 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "地解<br/>將星";
                            model.LabelFlowMonthBad11 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = "陌越";
                            model.LabelFlowMonthBad1 = "病符<br/>六害";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad3 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood4 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad4 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood5 = "太陰";
                            model.LabelFlowMonthBad5 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood6 = "三台";
                            model.LabelFlowMonthBad6 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood7 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad7 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空";
                            model.LabelFlowMonthBad8 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood9 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad9 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "地解<br/>將星";
                            model.LabelFlowMonthBad10 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood12 = "驛馬";
                            model.LabelFlowMonthBad12 = "天狗<br/>天哭<br/>吊客";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad2 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood3 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad3 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood4 = "太陰";
                            model.LabelFlowMonthBad4 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood5 = "三台";
                            model.LabelFlowMonthBad5 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood6 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad6 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空";
                            model.LabelFlowMonthBad7 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood8 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad8 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "地解<br/>將星";
                            model.LabelFlowMonthBad9 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood11 = "驛馬";
                            model.LabelFlowMonthBad11 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood12 = "陌越";
                            model.LabelFlowMonthBad12 = "病符<br/>六害";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "太陽<br/>天喜";
                            model.LabelFlowMonthBad1 = "孤神<br/>天空<br/>劫殺<br/>晦氣";
                            model.LabelFlowMonthGood2 = "天解<br/>解神<br/>八座";
                            model.LabelFlowMonthBad2 = "地喪<br/>喪門<br/>災殺<br/>浮沉<br/>血刃<br/>囚獄";
                            model.LabelFlowMonthGood3 = "太陰";
                            model.LabelFlowMonthBad3 = "天殺<br/>歲殺<br/>的殺<br/>卒暴<br/>貫索<br/>勾神";
                            model.LabelFlowMonthGood4 = "三台";
                            model.LabelFlowMonthBad4 = "吞陷<br/>五鬼<br/>地殺<br/>官符<br/>飛符<br/>指背";
                            model.LabelFlowMonthGood5 = "月德<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad5 = "年殺<br/>咸池<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空";
                            model.LabelFlowMonthBad6 = "闌干<br/>豹尾<br/>月殺<br/>歲破<br/>破碎<br/>大耗";
                            model.LabelFlowMonthGood7 = "紫微<br/>龍德<br/>紅鸞";
                            model.LabelFlowMonthBad7 = "暴敗<br/>天厄<br/>亡神<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "地解<br/>將星";
                            model.LabelFlowMonthBad8 = "飛廉<br/>天殺<br/>白虎<br/>披頭";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "披麻<br/>陰殺<br/>卷舌<br/>寡宿";
                            model.LabelFlowMonthGood10 = "驛馬";
                            model.LabelFlowMonthBad10 = "天狗<br/>天哭<br/>吊客";
                            model.LabelFlowMonthGood11 = "陌越";
                            model.LabelFlowMonthBad11 = "病符<br/>六害";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "伏尸<br/>劍鋒<br/>太歲<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
                case "亥":
                    #region 亥

                    #region LuYuan&&Wenchang
                    switch (model.LabelE1)
                    {
                        case "乙":
                            model.LabelLuYuan = "卯";
                            model.LabelWenchang = "午";
                            break;
                        case "丁":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "己":
                            model.LabelLuYuan = "午";
                            model.LabelWenchang = "酉";
                            break;
                        case "辛":
                            model.LabelLuYuan = "酉";
                            model.LabelWenchang = "子";
                            break;
                        case "癸":
                            model.LabelLuYuan = "子";
                            model.LabelWenchang = "卯";
                            break;
                    }
                    #endregion

                    switch (model.LabelLifePalaceD)
                    {
                        case "子":
                            #region 子
                            model.LabelFlowMonthGood1 = "太陽";
                            model.LabelFlowMonthBad1 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood3 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad3 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood4 = "三台<br/>將星";
                            model.LabelFlowMonthBad4 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood5 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad5 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood6 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad6 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood7 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad7 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood9 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad9 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood11 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad11 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood12 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad12 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            #endregion
                            break;
                        case "丑":
                            #region 丑
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood2 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad2 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood3 = "三台<br/>將星";
                            model.LabelFlowMonthBad3 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood4 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad4 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood5 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad5 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood6 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad6 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood8 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad8 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood10 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad10 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood11 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad11 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood12 = "太陽";
                            model.LabelFlowMonthBad12 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            #endregion
                            break;
                        case "寅":
                            #region 寅
                            model.LabelFlowMonthGood1 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad1 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood2 = "三台<br/>將星";
                            model.LabelFlowMonthBad2 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood3 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad3 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood4 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad4 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood5 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad5 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood7 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad7 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood9 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad9 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood10 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad10 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood11 = "太陽";
                            model.LabelFlowMonthBad11 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            #endregion
                            break;
                        case "卯":
                            #region 卯
                            model.LabelFlowMonthGood1 = "三台<br/>將星";
                            model.LabelFlowMonthBad1 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood2 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad2 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood3 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad3 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood4 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad4 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood6 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad6 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood8 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad8 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood9 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad9 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood10 = "太陽";
                            model.LabelFlowMonthBad10 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood12 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad12 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            #endregion
                            break;
                        case "辰":
                            #region 辰
                            model.LabelFlowMonthGood1 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad1 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood2 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad2 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood3 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad3 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood5 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad5 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood7 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad7 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood8 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad8 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood9 = "太陽";
                            model.LabelFlowMonthBad9 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood11 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad11 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood12 = "三台<br/>將星";
                            model.LabelFlowMonthBad12 = "飛符<br/>官符<br/>五鬼";
                            #endregion
                            break;
                        case "巳":
                            #region 巳
                            model.LabelFlowMonthGood1 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad1 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood2 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad2 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood4 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad4 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood6 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad6 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood7 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad7 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood8 = "太陽";
                            model.LabelFlowMonthBad8 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood10 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad10 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood11 = "三台<br/>將星";
                            model.LabelFlowMonthBad11 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood12 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad12 = "陰殺<br/>死符<br/>小耗";
                            #endregion
                            break;
                        case "午":
                            #region 午
                            model.LabelFlowMonthGood1 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad1 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood3 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad3 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood5 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad5 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood6 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad6 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood7 = "太陽";
                            model.LabelFlowMonthBad7 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood8 = string.Empty;
                            model.LabelFlowMonthBad8 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood9 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad9 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood10 = "三台<br/>將星";
                            model.LabelFlowMonthBad10 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood11 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad11 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood12 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad12 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            #endregion
                            break;
                        case "未":
                            #region 未
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood2 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad2 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood4 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad4 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood5 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad5 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood6 = "太陽";
                            model.LabelFlowMonthBad6 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood7 = string.Empty;
                            model.LabelFlowMonthBad7 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood8 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad8 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood9 = "三台<br/>將星";
                            model.LabelFlowMonthBad9 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood10 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad10 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood11 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad11 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood12 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad12 = "六害<br/>天厄<br/>暴敗";
                            #endregion
                            break;
                        case "申":
                            #region 申
                            model.LabelFlowMonthGood1 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad1 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood2 = string.Empty;
                            model.LabelFlowMonthBad2 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood3 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad3 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood4 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad4 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood5 = "太陽";
                            model.LabelFlowMonthBad5 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood6 = string.Empty;
                            model.LabelFlowMonthBad6 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood7 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad7 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood8 = "三台<br/>將星";
                            model.LabelFlowMonthBad8 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood9 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad9 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood10 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad10 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood11 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad11 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            #endregion
                            break;
                        case "酉":
                            #region 酉
                            model.LabelFlowMonthGood1 = string.Empty;
                            model.LabelFlowMonthBad1 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood2 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad2 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood3 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad3 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood4 = "太陽";
                            model.LabelFlowMonthBad4 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood5 = string.Empty;
                            model.LabelFlowMonthBad5 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood6 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad6 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood7 = "三台<br/>將星";
                            model.LabelFlowMonthBad7 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood8 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad8 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood9 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad9 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood10 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad10 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood12 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad12 = "披麻<br/>卷舌<br/>劫殺";
                            #endregion
                            break;
                        case "戌":
                            #region 戌
                            model.LabelFlowMonthGood1 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad1 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            model.LabelFlowMonthGood2 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad2 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood3 = "太陽";
                            model.LabelFlowMonthBad3 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood4 = string.Empty;
                            model.LabelFlowMonthBad4 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood5 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad5 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood6 = "三台<br/>將星";
                            model.LabelFlowMonthBad6 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood7 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad7 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood8 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad8 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood9 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad9 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood10 = string.Empty;
                            model.LabelFlowMonthBad10 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood11 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad11 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood12 = string.Empty;
                            model.LabelFlowMonthBad12 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            #endregion
                            break;
                        case "亥":
                            #region 亥
                            model.LabelFlowMonthGood1 = "解神<br/><br/>將星<br/>八座";
                            model.LabelFlowMonthBad1 = "指背<br/>浮沉<br/>血刃<br/>太歲<br/>地殺<br/>劍鋒<br/>伏尸";
                            model.LabelFlowMonthGood2 = "太陽";
                            model.LabelFlowMonthBad2 = "年殺<br/>天空<br/>咸池<br/>晦氣";
                            model.LabelFlowMonthGood3 = string.Empty;
                            model.LabelFlowMonthBad3 = "地喪<br/>月殺<br/>喪門<br/>豹尾";
                            model.LabelFlowMonthGood4 = "太陰<br/>玉堂<br/>歲合";
                            model.LabelFlowMonthBad4 = "孤神<br/>貫索<br/>勾神<br/>亡神<br/>卒暴<br/>吞陷<br/>天官<br/>天符";
                            model.LabelFlowMonthGood5 = "三台<br/>將星";
                            model.LabelFlowMonthBad5 = "飛符<br/>官符<br/>五鬼";
                            model.LabelFlowMonthGood6 = "紅鸞<br/>月德<br/>扳鞍";
                            model.LabelFlowMonthBad6 = "陰殺<br/>死符<br/>小耗";
                            model.LabelFlowMonthGood7 = "月空<br/>驛馬";
                            model.LabelFlowMonthBad7 = "大耗<br/>破碎<br/>歲破<br/>披頭<br/>闌干";
                            model.LabelFlowMonthGood8 = "龍德<br/>紫微<br/>地解";
                            model.LabelFlowMonthBad8 = "六害<br/>天厄<br/>暴敗";
                            model.LabelFlowMonthGood9 = string.Empty;
                            model.LabelFlowMonthBad9 = "天殺<br/>飛廉<br/>天哭<br/>白虎<br/>黃旛<br/>華蓋";
                            model.LabelFlowMonthGood10 = "天德<br/>福德<br/>福星";
                            model.LabelFlowMonthBad10 = "披麻<br/>卷舌<br/>劫殺";
                            model.LabelFlowMonthGood11 = string.Empty;
                            model.LabelFlowMonthBad11 = "天狗<br/>囚獄<br/>吊客<br/>的殺<br/>災殺";
                            model.LabelFlowMonthGood12 = "陌越<br/>天喜";
                            model.LabelFlowMonthBad12 = "病符<br/>天殺<br/>歲殺<br/>寡宿";
                            #endregion
                            break;
                    }
                    #endregion
                    break;
            }
        }

        /// <summary>
        /// 取得流月干支
        /// </summary>
        /// <param name="model"></param>
        private void GetFlowMonthShenShaText(ref EightTextModels model)
        {
            string fleeting = !string.IsNullOrEmpty(model.ddlFleeting) ? model.ddlFleeting : DateTime.Now.Year.ToString();
            string nowTStr = fleeting.Substring(fleeting.Length - 1, 1);
            string nowT = GetYearT(nowTStr);

            model.LabelFlowMonthD1 = "寅";
            model.LabelFlowMonthT1 = GetMonthT(nowT, model.LabelFlowMonthD1);

            int i1 = GetTNum(model.LabelFlowMonthT1);
            int i2 = GetDNum(model.LabelFlowMonthD1);

            for (int lblCount = 3; lblCount <= 24; lblCount++)
            {
                if (CheckOddNumber(lblCount))
                {
                    if (i1 < 10)
                        i1++;
                    else
                        i1 = 1;
                }
                else
                {
                    if (i2 < 12)
                        i2++;
                    else
                        i2 = 1;
                }

                if (lblCount == 3)
                    model.LabelFlowMonthT2 = GetT(i1.ToString());
                else if (lblCount == 4)
                    model.LabelFlowMonthD2 = GetD(i2.ToString());
                else if (lblCount == 5)
                    model.LabelFlowMonthT3 = GetT(i1.ToString());
                else if (lblCount == 6)
                    model.LabelFlowMonthD3 = GetD(i2.ToString());
                else if (lblCount == 7)
                    model.LabelFlowMonthT4 = GetT(i1.ToString());
                else if (lblCount == 8)
                    model.LabelFlowMonthD4 = GetD(i2.ToString());
                else if (lblCount == 9)
                    model.LabelFlowMonthT5 = GetT(i1.ToString());
                else if (lblCount == 10)
                    model.LabelFlowMonthD5 = GetD(i2.ToString());
                else if (lblCount == 11)
                    model.LabelFlowMonthT6 = GetT(i1.ToString());
                else if (lblCount == 12)
                    model.LabelFlowMonthD6 = GetD(i2.ToString());
                else if (lblCount == 13)
                    model.LabelFlowMonthT7 = GetT(i1.ToString());
                else if (lblCount == 14)
                    model.LabelFlowMonthD7 = GetD(i2.ToString());
                else if (lblCount == 15)
                    model.LabelFlowMonthT8 = GetT(i1.ToString());
                else if (lblCount == 16)
                    model.LabelFlowMonthD8 = GetD(i2.ToString());
                else if (lblCount == 17)
                    model.LabelFlowMonthT9 = GetT(i1.ToString());
                else if (lblCount == 18)
                    model.LabelFlowMonthD9 = GetD(i2.ToString());
                else if (lblCount == 19)
                    model.LabelFlowMonthT10 = GetT(i1.ToString());
                else if (lblCount == 20)
                    model.LabelFlowMonthD10 = GetD(i2.ToString());
                else if (lblCount == 21)
                    model.LabelFlowMonthT11 = GetT(i1.ToString());
                else if (lblCount == 22)
                    model.LabelFlowMonthD11 = GetD(i2.ToString());
                else if (lblCount == 23)
                    model.LabelFlowMonthT12 = GetT(i1.ToString());
                else if (lblCount == 24)
                    model.LabelFlowMonthD12 = GetD(i2.ToString());
            }
        }

        /// <summary>
        /// 取得流月十神
        /// </summary>
        /// <param name="model"></param>
        private void GetFlowMonthTen(ref EightTextModels model)
        {
            string tenStr = string.Empty;
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT1);
            model.LabelFlowMonthTenT1 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD1 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT2);
            model.LabelFlowMonthTenT2 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD2 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT3);
            model.LabelFlowMonthTenT3 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD3 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT4);
            model.LabelFlowMonthTenT4 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD4 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT5);
            model.LabelFlowMonthTenT5 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD5 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT6);
            model.LabelFlowMonthTenT6 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD6 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT7);
            model.LabelFlowMonthTenT7 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD7 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT8);
            model.LabelFlowMonthTenT8 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD8 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT9);
            model.LabelFlowMonthTenT9 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD9 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT10);
            model.LabelFlowMonthTenT10 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD10 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT11);
            model.LabelFlowMonthTenT11 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD11 = tenStr.Substring(1, 1);
            tenStr = GetTenGod(model.LabelE5, model.LabelFlowMonthT12);
            model.LabelFlowMonthTenT12 = tenStr.Substring(0, 1);
            model.LabelFlowMonthTenD12 = tenStr.Substring(1, 1);
        }

        #endregion

        #endregion
    }
}
