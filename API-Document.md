<!DOCTYPE html>
<h1>전국 사업자 연합 커뮤니티 애플리케이션</h1>
<div class="details">
<span id="revnumber">version 0.0.1-SNAPSHOT</span>
</div>
<div id="toc" class="toc2">
<div id="toctitle">Table of Contents</div>
<ul class="sectlevel1">
<li><a href="#_membercontroller">1. MemberController</a>
<ul class="sectlevel2">
<li><a href="#_회원_목록_조회">1.1. 회원 목록 조회</a></li>
<li><a href="#_업종별_회원_정보_조회">1.2. 업종별 회원 정보 조회</a></li>
<li><a href="#_지역별_회원_정보_조회">1.3. 지역별 회원 정보 조회</a></li>
<li><a href="#_업종지역별_회원_정보_조회">1.4. 업종&amp;지역별 회원 정보 조회</a></li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<div id="preamble">
<div class="sectionbody">
<div class="paragraph">
<p>Kim Ji Hun &lt;<a href="mailto:jihun.kim@codestates.com">jihun.kim@codestates.com</a>&gt;</p>
</div>
<div class="paragraph">
<p>v1.0.0, 2022.08.17</p>
</div>
<hr>
<div class="paragraph">
<p>API 문서 개요</p>
</div>
<div class="literalblock">
<div class="content">
<pre> 이 문서는 전국 사업자 연합 커뮤니티 어플리케이션에 대한 API 문서입니다.
 이 문서를 통해 API의 구체적인 사용법을 알 수 있습니다.
CAUTION: 이 문서는 학습용으로 일부 기능에 제한이 있습니다. 기능 제한 사항에 대해 알고 싶다면 담당자에게 문의 하세요</pre>
</div>
</div>
<hr>
<div class="imageblock">
<div class="content">
<img src="https://spring.io/images/spring-logo-9146a4d3298760c2e7e49595184e1975.svg" alt="spring">
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_membercontroller">1. MemberController</h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_회원_목록_조회">1.1. 회원 목록 조회</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members' -i -X GET</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1717

{
  "data" : [ {
    "memberId" : 1,
    "name" : "김코딩",
    "sex" : "M",
    "companyName" : "프로젝트스테이츠",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 3,
      "type" : "교육업"
    }
  }, {
    "memberId" : 2,
    "name" : "김코딩",
    "sex" : "M",
    "companyName" : "쿄쿄치킨집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 3,
    "name" : "이코딩",
    "sex" : "M",
    "companyName" : "개성만두집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 4,
    "name" : "박코딩",
    "sex" : "W",
    "companyName" : "페리카나",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 5,
    "name" : "지코딩",
    "sex" : "W",
    "companyName" : "호호스테이츠",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 3,
      "type" : "교육업"
    }
  }, {
    "memberId" : 6,
    "name" : "성코딩",
    "sex" : "M",
    "companyName" : "킥킥금융",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 2,
      "type" : "금융업"
    }
  } ]
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 1. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사업장이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_업종별_회원_정보_조회">1.2. 업종별 회원 정보 조회</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members?typeId=1' -i -X GET</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members?typeId=1 HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 2. request-parameters</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>typeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 862

{
  "data" : [ {
    "memberId" : 2,
    "name" : "김코딩",
    "sex" : "M",
    "companyName" : "쿄쿄치킨집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 3,
    "name" : "이코딩",
    "sex" : "M",
    "companyName" : "개성만두집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 4,
    "name" : "박코딩",
    "sex" : "W",
    "companyName" : "페리카나",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  } ]
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 3. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사업장이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_지역별_회원_정보_조회">1.3. 지역별 회원 정보 조회</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members?locationId=2' -i -X GET</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members?locationId=2 HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 4. request-parameters</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>locationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 862

{
  "data" : [ {
    "memberId" : 4,
    "name" : "박코딩",
    "sex" : "W",
    "companyName" : "페리카나",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 5,
    "name" : "지코딩",
    "sex" : "W",
    "companyName" : "호호스테이츠",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 3,
      "type" : "교육업"
    }
  }, {
    "memberId" : 6,
    "name" : "성코딩",
    "sex" : "M",
    "companyName" : "킥킥금융",
    "companyLocation" : {
      "locationId" : 2,
      "location" : "부천"
    },
    "companyType" : {
      "typeId" : 2,
      "type" : "금융업"
    }
  } ]
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 5. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사업장이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_업종지역별_회원_정보_조회">1.4. 업종&amp;지역별 회원 정보 조회</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members?typeId=1&amp;locationId=1' -i -X GET</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members?typeId=1&amp;locationId=1 HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 6. request-parameters</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>typeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>locationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 583

{
  "data" : [ {
    "memberId" : 2,
    "name" : "김코딩",
    "sex" : "M",
    "companyName" : "쿄쿄치킨집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  }, {
    "memberId" : 3,
    "name" : "이코딩",
    "sex" : "M",
    "companyName" : "개성만두집",
    "companyLocation" : {
      "locationId" : 1,
      "location" : "서울"
    },
    "companyType" : {
      "typeId" : 1,
      "type" : "요식업"
    }
  } ]
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 7. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사업장이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data[].companyType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">업종</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div id="footer">
<div id="footer-text">
Version 0.0.1-SNAPSHOT<br>
Last updated 2022-08-17 14:05:42 +0900
</div>
</div>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/prettify/r298/prettify.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/prettify/r298/run_prettify.min.js"></script>
</body>
</html>