@model EightTextMVC.Controllers.EightTextController.EightText

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<script type="text/javascript">
    $(function () {
        $('#myTab li').click(function () {
            $('#myTab li').removeClass('active');
            $(this).addClass('active');
        });

        $('#ddlMonth').change(function () {
            $.ajax({
                url: '@Url.Action("GetDayListItem")' + '?year=' + $('#ddlYear').val() + '&month=' + $(this).val(),
                type: 'GET',
                dataType: 'json',
                success: SetValue
            });
        });

        //$('#myTabs a').click(function (e) {
        //    e.preventDefault()
        //    $(this).tab('show')
        //})

        //$('#myTabs a[href="#profile"]').tab('show') // Select tab by name
        //$('#myTabs a:first').tab('show') // Select first tab
        //$('#myTabs a:last').tab('show') // Select last tab
        //$('#myTabs li:eq(2) a').tab('show') // Select third tab (0-indexed)
    });

    function SetValue(data) {
        $('#ddlDay').empty();
        for (var i = 0; i < data.length; i++) {
            $('#ddlDay').append(
                $('<option></option>').attr('value', data[i].Value).text(data[i].Text)
            );
        }
    }
</script>

<h2>八字</h2>

@*<form class="form-horizontal">*@
@using (Html.BeginForm("Run", "EightText", new { }, FormMethod.Post, new { @class = "form-horizontal", role = "form" }))
{ 
    <div>
        <div class="form-group">
            <label for="inputEmail3" class="col-sm-2 control-label">性別</label>
            <div class="col-sm-10">
                @*<input type="email" class="form-control" id="inputEmail3" placeholder="Email">*@
                @Html.DropDownList("ddlSex", ViewBag.ddlSex != null ? (ViewBag.ddlSex as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
            </div>
        </div>
        <div class="form-group">
            <label for="inputPassword3" class="col-sm-2 control-label">出生年</label>
            <div class="col-sm-10">
                @*<input type="password" class="form-control" id="inputPassword3" placeholder="Password">*@
                @Html.DropDownList("ddlYear", ViewBag.ddlYear != null ? (ViewBag.ddlYear as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
            </div>
        </div>
        <div class="form-group">
            <label class="col-sm-2 control-label">出生月</label>
            <div class="col-sm-10">
                @Html.DropDownList("ddlMonth", ViewBag.ddlMonth != null ? (ViewBag.ddlMonth as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
            </div>
        </div>
        <div class="form-group">
            <label class="col-sm-2 control-label">出生日</label>
            <div class="col-sm-10">
                @Html.DropDownList("ddlDay", ViewBag.ddlDay != null ? (ViewBag.ddlDay as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
            </div>
        </div>
        <div class="form-group">
            <label class="col-sm-2 control-label">出生時間</label>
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
        @*<div class="form-group">
        <div class="col-sm-offset-2 col-sm-10">
          <div class="checkbox">
            <label>
              <input type="checkbox"> Remember me
            </label>
          </div>
        </div>
      </div>*@
        <div class="form-group">
            <div class="col-sm-offset-2 col-sm-10">
                <button type="submit" class="btn btn-default" onclick="showProgressBar();">Sign in</button>
            </div>
        </div>
    </div>

    <div>
        <div class="form-group">
            <div class="col-sm-2">
                @Html.Label("LabelE7", Model.LabelE7 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE5", Model.LabelE5 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE3", Model.LabelE3 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE1", Model.LabelE1 ?? string.Empty, new {@class = "control-label"})
            </div>
        </div>
        <div class="form-group">
            <div class="col-sm-2">
                @Html.Label("LabelE8", Model.LabelE8 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE6", Model.LabelE6 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE4", Model.LabelE4 ?? string.Empty, new {@class = "control-label"})
            </div>
            <div class="col-sm-2">
                @Html.Label("LabelE2", Model.LabelE2 ?? string.Empty, new {@class = "control-label"})
            </div>
        </div>
    </div>
    
    @*<ul class="nav nav-tabs" id="myTab">
        <li class="active"><a href="#home">Home</a></li>
        <li><a href="#profile">Profile</a></li>
        <li><a href="#messages">Messages</a></li>
        <li><a href="#settings">Settings</a></li>
    </ul>

    <div class="tab-content">
        <div class="tab-pane active" id="home">...</div>
        <div class="tab-pane" id="profile">...</div>
        <div class="tab-pane" id="messages">...</div>
        <div class="tab-pane" id="settings">...</div>
    </div>*@
}
@*</form>*@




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

        public class EightText
        {
            public string ddlSex { get; set; }
            public string ddlYear { get; set; }
            public string ddlMonth { get; set; }
            public string ddlDay { get; set; }
            public string ddlHour { get; set; }
            public string ddlMinute { get; set; }
            public string LabelE1 { get; set; }
            public string LabelE2 { get; set; }
            public string LabelE3 { get; set; }
            public string LabelE4 { get; set; }
            public string LabelE5 { get; set; }
            public string LabelE6 { get; set; }
            public string LabelE7 { get; set; }
            public string LabelE8 { get; set; }
        }

        #endregion

        public ActionResult Index(EightText model)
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
        public ActionResult Run(EightText model)
        {
            #region Get Eight Text

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = GetYearT(tStr);
            model.LabelE2 = GetYearD(num.ToString());

            #endregion

            #region Get Dayun

            bool isBack = false;
            int iYearT = GetTNum(model.LabelE1);
            int iMonthT = GetTNum(model.LabelE3);
            int iMonthD = GetDNum(model.LabelE4);

            if (model.ddlSex == "1")
            {
                if (!CheckOddNumber(iYearT))
                    isBack = true;
            }
            else
            {
                if (CheckOddNumber(iYearT))
                    isBack = true;
            }

            #endregion

            return RedirectToAction("Index", model);
        }

        public ActionResult GetDayListItem(string year = null, string month = null)
        {
            return Json(GetDaySelectListItem(year, month), JsonRequestBehavior.AllowGet);
        }

        #region Private function

        #region Get DropDownList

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

        private void GetMonthList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 1; i <= 12; i++)
            {
                SelectListItem li = new SelectListItem();
                li.Text = li.Value = i.ToString();
                liList.Add(li);
            }
            ViewBag.ddlMonth = liList;
        }

        private void GetDayList(string year = null, string month = null)
        {
            List<SelectListItem> liList = GetDaySelectListItem(year, month);
            ViewBag.ddlDay = liList;
        }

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

        #endregion

        #region Get Eight Text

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

        //private string GetMonthD(string year, string month, string day, string hour, string minute)
        //{
        //    string result = string.Empty;
        //    string hmStr = " 00:00";
        //    //1 月份
        //    int iYear = int.Parse(year);
        //    string dayStr = string.Empty, day2Str = string.Empty, dayStr2 = string.Empty, day2Str2 = string.Empty, color24Str = string.Empty;
        //    Get24TB(iYear - 1, 12, ref dayStr, ref day2Str);
        //    Get24TB(iYear + 1, 1, ref dayStr2, ref day2Str2);

        //    DateTime cDate = Convert.ToDateTime(year + "/" + month + "/" + day + " " + hour + ":" + minute);

        //    if (Convert.ToDateTime(year + "/" + Label24_3.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_5.Text + hmStr))
        //    {
        //        result = "寅";
        //        color24Str = "'10,23,35,47,60'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_5.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_7.Text + hmStr))
        //    {
        //        result = "卯";
        //        color24Str = "'9,22,34,46,59'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_7.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_9.Text + hmStr))
        //    {
        //        result = "辰";
        //        color24Str = "'8,21,33,45,58'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_9.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_11.Text + hmStr))
        //    {
        //        result = "巳";
        //        color24Str = "'7,20,32,44,57'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_11.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_13.Text + hmStr))
        //    {
        //        result = "午";
        //        color24Str = "'6,19,31,43,56'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_13.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_15.Text + hmStr))
        //    {
        //        result = "未";
        //        color24Str = "'5,18,30,42,55'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_15.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_17.Text + hmStr))
        //    {
        //        result = "申";
        //        color24Str = "'4,17,29,41,54'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_17.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_19.Text + hmStr))
        //    {
        //        result = "酉";
        //        color24Str = "'3,16,28,40,53'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_19.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_21.Text + hmStr))
        //    {
        //        result = "戌";
        //        color24Str = "'2,15,27,39,52'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_21.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_23.Text + hmStr))
        //    {
        //        result = "亥";
        //        color24Str = "'1,14,26,38,51'";
        //    }
        //    else if (Convert.ToDateTime((iYear - 1).ToString() + "/" + dayStr + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_1.Text + hmStr) ||
        //        Convert.ToDateTime(year + "/" + Label24_23.Text + hmStr) <= cDate && cDate < Convert.ToDateTime((iYear + 1).ToString() + "/" + dayStr2 + hmStr))
        //    {
        //        result = "子";
        //        color24Str = "'0,13,25,37,50'";
        //    }
        //    else if (Convert.ToDateTime(year + "/" + Label24_1.Text + hmStr) <= cDate && cDate < Convert.ToDateTime(year + "/" + Label24_3.Text + hmStr))
        //    {
        //        result = "丑";
        //        color24Str = "'11,24,36,48,61'";
        //    }

        //    ScriptManager.RegisterStartupScript(this.Page, this.Page.GetType(), "Run24Color", string.Format("Run24Color({0});", color24Str), true);

        //    return result;
        //}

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

        #endregion

        #region Get Dayun

        private bool CheckOddNumber(int num)
        {
            return (num % 2 == 1);
        }

        #endregion

        #region Get 24 Days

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

        #endregion
    }
}
