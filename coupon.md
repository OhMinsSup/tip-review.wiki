```javascript
console.log(coupon);

var datePickerParams = Object.freeze({
    detailIssuer_datePickerName: 'couponDetailIssuer_dateRange',
    detailIssuer_startDateName: 'beginCouponDetailIssuer',
    detailIssuer_endDateName: 'endCouponDetailIssuer',

    detailIssuerUse_datePickerName: 'couponDetailIssuerUse_dateRange',
    detailIssuerUse_startDateName: 'beginCouponDetailIssuerUse',
    detailIssuerUse_endDateName: 'endCouponDetailIssuerUse',
})

var courseModal = new CourseSelectModal('[data-select-course-modal-container]');
var classModal = new ClassSelectModal('[data-select-class-modal-container]');
var couponTable = new CouponTable('[data-circular-coupon-table]', coupon.discountAllocations);

var couponDetailIssuerDate = new DatePicker(
    datePickerParams.detailIssuer_datePickerName,
    "always",
    datePickerParams.detailIssuer_startDateName,
    datePickerParams.detailIssuer_endDateName
);

var couponDetailIssuerUseDate = new DatePicker(
    datePickerParams.detailIssuerUse_datePickerName,
    "always",
    datePickerParams.detailIssuerUse_startDateName,
    datePickerParams.detailIssuerUse_endDateName
);

couponDetailIssuerDate.initializationByAlways(coupon.availableStartTime, coupon.availableEndTime);
couponDetailIssuerUseDate.initializationByAlways(coupon.issueStartTime, coupon.issueEndTime);

var makeSelectBoxByMetaData = function (iterator, selector, selectedText) {
    var $selector = $('[' + selector + ']');
    var defaultOption = '<option value="null">전체</option>';
    var htmlStr = defaultOption + iterator.map(function (meta) {
        var selected = meta.idx === selectedText ? 'selected' : "";
            return (
                '<option '+ selected +' value="' + meta.idx + '">' + meta.title + '</option>'
            );
    }).join('');
    $selector.html(htmlStr);
};

var dateDiff = function (startDate, endDate) {
    var diffDate_start = startDate instanceof Date ? startDate : new Date(startDate);
    var diffDate_end = endDate instanceof Date ? endDate : new Date(endDate);

    diffDate_start = new Date(diffDate_start.getFullYear(), diffDate_start.getMonth()+1, diffDate_start.getDate());
    diffDate_end = new Date(diffDate_end.getFullYear(), diffDate_end.getMonth()+1, diffDate_end.getDate());

    var diff = Math.abs(diffDate_end.getTime() - diffDate_start.getTime());
    diff = Math.ceil(diff / (1000 * 3600 * 24));

    return diff;
}


var setCouponTypeContainer = function() {
    var type = $('[name=coupon-detail-type]:checked').val();
    if (type === 'DISCOUNT') {
        $('[data-coupon-type-form]').html(function() {
            var html =
            '<div class="row" style="padding:15px;flex-direction: column;">' +
            '   <label class="control-table">할인방식</label>' +
            '   <div class="form-group" style="margin:0px">' +
            '       <label class="custom-control custom-radio"style="display:inline-block;">' +
            '           <input name="coupon-detail-type-discount" type="radio" value="PRICE" class="custom-control-input">' +
            '           <span class="custom-control-label">금액</span>' +
            '       </label>' +
            '       <label class="custom-control custom-radio"style="display:inline-block;margin-left:1rem;">' +
            '           <input name="coupon-detail-type-discount" type="radio" value="RATE" class="custom-control-input">' +
            '           <span class="custom-control-label">할인율</span>' +
            '       </label>' +
            '   </div>' +
            '</div>'
            return html;
        })

        var discountType = coupon.discountType === 'P' ? 'PRICE' : 'RATE'
        $('input:radio[name=coupon-detail-type-discount]:input[value=' + discountType + ']').attr("checked", 'true');

        if (discountType === 'PRICE') {
            $('[data-coupon-discount-type-form] #rate').empty();
            $('[data-coupon-discount-type-form] #rate').empty();
                api.getSalePrices().then(function(price) {
                    $('[data-coupon-discount-type-form] #price').html(function() {
                        var html =
                        '<div class="row p-20" style="flex-direction:column;">' +
                        '   <label class="control-table">가격할인</label>' +
                        '   <div class="custom-form-group">' +
                        '       <select class="form-control" data-detail-type-discount-price>' +
                        '       </select>'
                        '   </div>'
                        '</div>';
                        return html;
                    })
                return makeSelectBoxByMetaData(price, 'data-detail-type-discount-price', coupon.discountPriceIdx);
            })

        } else if (discountType === 'RATE') {
            $('[data-coupon-discount-type-form] #price').empty();
            $('[data-coupon-discount-type-form] #rate').html(function() {
                var html =
                '<div class="row p-20" style="flex-direction: column;">' +
                '   <label class="control-table">할인율</label>' +
                '   <div class="custom-form-group" style="display:flex;">' +
                '       <input type="text" class="form-control" value="' + coupon.discountRate + '">' +
                '       <lable style="line-height:2.2;padding-left:5px;padding-right:5px;">%</lable>' +
                '   </div>'
                '</div>';
                return html
            })

        }
    } else if (type === 'PERIOD'){
        $('[data-coupon-discount-type-form] #rate').empty();
        $('[data-coupon-discount-type-form] #price').empty();
        $('[data-coupon-type-form]').html(function() {
            var html =
            '<div class="row" style="padding:15px;flex-direction: column;">'+
            '   <label class="control-table">기간설정</label>' +
            '   <div class="custom-form-group">' +
            '       <select data-detail-type-period>' +
            '       </select>' +
            '   </div>' +
            '</div>'
            return html;
        })
        return makeSelectBoxByMetaData([{ idx: 10, title: '10주' }], 'data-regist-type-period', coupon.availableDays);
    }
}


var setCouponIssuer = function() {
    api.getCouponIssueTypes().then(function(issueTypes) {
        var $issueTypes = $('[data-details-issue-types]');
        var htmlStr = issueTypes.reverse().map(function(issue, index) {
            var checked = issue.idx === coupon.issueTypeIdx ? 'checked' : '';
            return (
                '<label class="custom-control custom-radio" style="display:inline-block;">' +
                '    <input name="coupon-detail-issuer" type="radio" value="' + issue.idx + '" class="custom-control-input"'+ checked +'>' +
                '    <span class="custom-control-label">' + issue.title + '</span>' +
                '</label>'
            )
        }).join('');
        $issueTypes.html(htmlStr);
    })
}

var setCouponNameContainer = function() {
    api.getLanguages().then(function(languages) {
        sessionStorage.setItem('languages', JSON.stringify(languages));
        var htmlStr = [
            '<ul class="nav nav-tabs customtab" role="tablist">',
            languages.map(function (lang, index) {
                return (
                    '<li class="nav-item"><a class="nav-link ' + (index === 0 ?
                        'active' : '') +
                    '" role="tab" aria-selected="true" href="#lang-tab-' + lang
                    .idx + '"' +
                    'data-toggle="tab"><span class="hidden-sm-up"><i class="ti-home"></i></span><span' +
                    'class="hidden-xs-down">' + lang.title + '</span></a></li>'
                )
            }).join(""),
            '</ul>',
            '<div class="tab-content">',
            languages.map(function(lang, index) {
                return (
                    '<div class="tab-pane' + (index === 0 ? ' active' : '') +
                    '"  id="lang-tab-' + lang.idx + '" role="tabpanel">' +
                    '   <div class="row p-t-20"><input type="hidden" data-couponName-'+ lang.title +'/>' +
                    '       <div class="col-md-6 col-offset-md-6">' +
                    '           <div class="form-group">' +
                    '               <label class="control-label">'+ lang.title +' 쿠폰명<b' +
                    '                    style="color:red;">*</b></label>' +
                    '               <input type="text" name="name-' + lang.title +
                    '" class="form-control"' +
                    '                placeholder="쿠폰명을 입력해 주세요"/>' +
                    '           </div>' +
                    '       </div>' +
                    '   </div>' +
                    '</div>'
                )
            }).join(""),
            '</div>'
        ].join("");
        $('[data-couponName-container]').html(htmlStr);
    }).catch(alert)
}

var setCouponQtyInput = function() {
    if (coupon.qty) {
        $('#coupon-detail-quantity-count-wrap').html(function() {
            var html =
            '<input type="text" name="coupon-detail-quantity-count"' +
            ' value="' + coupon.qty +'"  min="0" max="100" step="1" limitbyte="100">';
            return html;
        })
    }
}

var setCouponDateDiff = function() {
    $('#coupon-detail-issuer-use-date').html(function() {
        var html =
        '<p>발급일로부터 사용가능한 날짜:' + coupon.availableDaysFromIssued + '일 </p>'
        return html;
    })
}

setCouponExp = function() {
    if (coupon.expirationType === 'E') {
        $('[name=issue-area]').css('display', 'none');
        $('[name=expiration-area]').css('display', 'block');
    } else {
        $('[name=expiration-area]').css('display', 'none');
        $('[name=issue-area]').css('display', 'block');
    }
}

var setCouponData = function() {
    var type = coupon.type === 'P' ? 'PERIOD' : 'DISCOUNT';
    var qty = coupon.qty ? 'true' : 'false';
    var auto = coupon.auto ? 'AUTO' : 'NO_AUTO';
    var codeQty = coupon.codeQty;
    var online = coupon.online;
    var issuable =  coupon.issuable;
    var memo = coupon.memo;
    var expirationType = coupon.expirationType;
    var couponCode = coupon.couponCode;

    $('input:radio[name=coupon-detail-type]:input[value=' + type  + ']').attr("checked", 'true');
    $('input:radio[name=coupon-detail-online]:input[value=' + online +']').attr('checked', 'true');
    $('input:radio[name=coupon-detail-quantity]:input[value=' + qty + ']').attr('checked', 'true');
    $('input:radio[name=coupon-detail-auto]:input[value=' + auto + ']').attr('checked', 'true');
    $('input:radio[name=coupon-detail-issuable]:input[value=' + issuable +']').attr('checked', 'true');
    $('input:radio[name=coupon-detail-expiration]:input[value=' + expirationType +']').attr('checked', 'true');
    $('[name=coupon-detail-couponCode]').val(couponCode)
    $('[name=coupon-detail-codeQty]').val(codeQty);
    $('[name=coupon-detail-memo]').val(memo);

    coupon.titles.map(function(title) {
        var { langIdx, text, lang } = title;
        $('[name=name-'+ lang +']').val(text);
    })

    setCouponIssuer();
    setCouponNameContainer();
    setCouponTypeContainer();
    setCouponQtyInput();
    setCouponDateDiff();
    setCouponExp();
}


var initialization = function() {
    couponDetailIssuerDate.initialization();
    couponDetailIssuerUseDate.initialization();

    setCouponData();

    classModal.init();
    courseModal.init();

    couponTable.init();
}

$(function() {
    initialization();
})

var convertValue = function(type) {
    switch(type) {
        case 'DISCOUNT':
            return 'D';
        case 'PERIOD':
            return 'P';
        case 'RATE':
            return 'R';
        case 'PRICE':
            return 'P';
        case 'ALL':
            return 'A';
        case 'COURSE':
            return 'P';
        case 'CLASS':
            return 'C';
        case 'AUTO':
            return true;
        case 'NO_AUTO':
            return false;
        default:
            break;
    }
}

var makeCouponObject = function() {
    var title = $('[name=coupon-detail-title]:checked').val();
    var type = $('[name=coupon-detail-type]:checked').val();
    var availableDays = $('[data-detail-type-preiod]').val();
    var discountType = $('[name=coupon-detail-type-discount]:checked').val();
    var discountPriceIdx = $('[data-detail-type-discount-price]').val();
    var discountRate = $('[name=rate]').val();

    if (!type) {
        alert('할인 유형을 선택해주세요');
        return;
    }

    if (type === 'PERIOD' && (!availableDays && availableDays <=0)) {
        alert('기간 타입을 설정해주세요');
        return;
    }

    if (type === 'DISCOUNT' && !discountType) {
        alert('할인 타입을 설정해주세요');
        return;
    }

    return {
        title,
        type: convertValue(type),
        availableDays: Number(availableDays),
        discountType: convertValue(discountType),
        discountRate: Number(discountRate),
        discountPriceIdx: Number(discountPriceIdx)
    }
}

var makeCouponSubObject = function() {
    var languages = JSON.parse(sessionStorage.getItem('languages'));
    var titles = languages.map(function (lang) {
        var langIdx = lang.idx;
        var text = $('[name=name-' + lang.title).val();
        return {
            langIdx: Number(langIdx),
            text: text
        };
    }).filter(function (title) {
        return [title.text, title.langIdx].every(Boolean);
    });

    var issueTypeIdx = $('[name=coupon-detail-issuer]:checked').val();
    var auto = $('[name=coupon-detail-auto]').val();
    var couponCode = $('[name=coupon-regist-couponCode]').val();
    var qty = $('[name=coupon-detail-quantity-count]').val();
    var memo = $('[name=coupon-detail-memo]').val();
    var online = $('[name=coupon-detail-online]:checked').val();
    var codeQty = $('[name=coupon-detail-codeQty]').val();
    var issuable = $('[name=coupon-detail-issuable]:checked').val();

    return {
        titles,
        issueTypeIdx: Number(issueTypeIdx),
        auto: convertValue(auto),
        couponCode,
        qty: Number(qty) || 0,
        memo,
        online,
        codeQty: Number(codeQty),
        issuable
    }
}

var makeExpirationSubmitObject = function() {
    var expirationType = $('[name=coupon-detail-expiration]:checked').val();
    var issueDate = couponDetailIssuerDate.getDateObject();
    var availableDate = couponDetailIssuerUseDate.getDateObject();

    if (expirationType === 'I') {
        if (!availableDate.beginCouponDetailIssuerUse || !availableDate.endCouponDetailIssuerUse) {
            alert('발급후 기간 설정해주세요')
            return;
        }

        return {
            expirationType,
            availableDaysFromIssued: dateDiff(availableDate.beginCouponDetailIssuerUse, availableDate.endCouponDetailIssuerUse),
            issueStartTime: availableDate.beginCouponDetailIssuerUse,
            issueEndTime: availableDate.endCouponDetailIssuerUse ,
            availableStartTime: 0,
            availableEndTime:  0,
        }
    } else {
        if (!issueDate.beginCouponDetailIssuer || !issueDate.endCouponDetailIssuer) {
            alert('발급 기간을 설정해주세요');
            return;
        }
        return {
            expirationType,
            availableStartTime: issueDate.beginCouponDetailIssuer,
            availableEndTime: issueDate.endCouponDetailIssuer,
            issueStartTime: 0,
            issueEndTime: 0,
            availableDaysFromIssued: 0,
        }
    }
}

var makeCouponContentTypeObject = function() {
    var contentType = $('[name=coupon-detail-content]:checked').val();
    var contentIdxs = contentType === 'COURSE' ? courseModal.getContentIdxs() : classModal.getContentIdxs();
    var expirationType = couponTable.requestPartners();

    if (!contentType) {
        alert('콘텐츠 유형을 선택해주세요');
        return;
    }
    return {
        discountAllocations: expirationType.data,
        contentType: convertValue(contentType),
        contentIdxs
    }
}

$('[name=coupon-detail-quantity]').on('change', function(event) {
    var qty = $(this).val();
    if (qty === 'true') {
        if (coupon.qty) {
            $('#coupon-detail-quantity-count-wrap').html(function() {
            var html =
                '<input type="number" name="coupon-detail-quantity-count"' +
                ' value="' + coupon.qty + '"  min="0" max="100" step="1" limitbyte="100">';
                return html;
            })
        } else {
            $('#coupon-detail-quantity-count-wrap').html(function() {
            var html =
                '<input type="number" name="coupon-detail-quantity-count"' +
                ' min="0" max="100" step="1" limitbyte="100">';
                return html;
            })
        }
    } else {
        $('#coupon-detail-quantity-count-wrap').empty();
    }
})

$('[name=coupon-detail-expiration]').on('change' , function() {
    var value = $(this).val();
    if (value === 'E') {
        $('[name=issue-area]').css('display', 'none');
        $('[name=expiration-area]').css('display', 'block');
    } else {
        $('[name=expiration-area]').css('display', 'none');
        $('[name=issue-area]').css('display', 'block');
    }
})


$('[name=coupon-detail-title]').on('keyup', function() {
    var value = $(this).val();
    var limit = $(this).attr('limitbyte')
    var strLength = 0;
    var strTitle = "";
    var strPiece = "";
    var check = false;

    for(var i = 0; i < value.length; i++) {
        var code = value.charCodeAt(i);
        var ch = value.substr(i,1).toUpperCase();
        strPiece = value.substr(i,1)
        code = parseInt(code);

        if ((ch < "0" || ch > "9") && (ch < "A" || ch > "Z") && ((code > 255) || (code < 0))){
            strLength = strLength + 3;
        } else {
            strLength = strLength + 1;
        }

        $('#title-limit-wrap').html(function() {
            var html = "<p>" + strLength + " / " + limit + " </p>"
            return html;
        })

        if (strLength > parseInt(limit)) {
            check = true;
            break;
        } else {
            strTitle = strTitle+strPiece;
        }
    }

    if (check) {
        alert('글자수가 300바이트를 넘어서는 안됩니다.');
    }
    $(this).val(strTitle);
})

$('#couponDetailIssuerUse_dateRange').on('change', function(event) {
    $('#coupon-detail-issuer-use-date').html(function() {
        var objectDate = couponDetailIssuerUseDate.getDateObject();
        var diff = dateDiff(objectDate.beginCouponDetailIssuerUse, objectDate.endCouponDetailIssuerUse);
        var html =
        '<p>발급일로부터 사용가능한 날짜:' + diff + '일 </p>'
        return html;
    })
})


$('[name=coupon-detail-type]').on('change', function(event) {
    var type = $(this).val();
    if (type === 'DISCOUNT') {
        $('[data-coupon-type-form]').empty();
        $('[data-coupon-type-form]').html(function() {
            var html =
            '<div class="row" style="padding:15px;flex-direction: column;">' +
            '   <label class="control-table">할인방식</label>' +
            '   <div class="form-group" style="margin:0px">' +
            '       <label class="custom-control custom-radio"style="display:inline-block;">' +
            '           <input name="coupon-detail-type-discount" type="radio" value="PRICE" class="custom-control-input">' +
            '           <span class="custom-control-label">금액</span>' +
            '       </label>' +
            '       <label class="custom-control custom-radio"style="display:inline-block;margin-left:1rem;">' +
            '           <input name="coupon-detail-type-discount" type="radio" value="RATE" class="custom-control-input">' +
            '           <span class="custom-control-label">할인율</span>' +
            '       </label>' +
            '   </div>' +
            '</div>'
            return html;
        })

        $('input:radio[name=coupon-detail-type-discount]:input[value=' + coupon.discountType + ']').attr("checked", 'true');

        $('[name=coupon-detail-type-discount]').on('change', function() {
            var type = $(this).val();
            if (type === 'PRICE') {
                $('[data-coupon-discount-type-form] #rate').empty();
                api.getSalePrices().then(function(price) {
                    $('[data-coupon-discount-type-form] #price').html(function() {
                        var html =
                        '<div class="row p-20" style="flex-direction:column;">' +
                        '   <label class="control-table">가격할인</label>' +
                        '   <div class="custom-form-group">' +
                        '       <select class="form-control" data-detail-type-discount-price>' +
                        '       </select>'
                        '   </div>'
                        '</div>';
                        return html;
                    })
                    return makeSelectBoxByMetaData(price, 'data-detail-type-discount-price', coupon.discountPriceIdx);
                })
            } else if (type === 'RATE') {
                $('[data-coupon-discount-type-form] #price').empty();
                $('[data-coupon-discount-type-form] #rate').html(function() {
                    var html =
                    '<div class="row p-20" style="flex-direction: column;">' +
                    '   <label class="control-table">할인율</label>' +
                    '   <div class="custom-form-group" style="display:flex;">' +
                    '       <input type="text" name="rate" class="form-control" value="' + coupon.discountRate + '">' +
                    '       <lable style="line-height:2.2;padding-left:5px;padding-right:5px;">율</lable>' +
                    '   </div>'
                    '</div>';
                    return html
                })
            }
        })

    } else if (type === 'PERIOD'){
        $('[data-coupon-discount-type-form] #rate').empty();
        $('[data-coupon-discount-type-form] #price').empty();
        $('[data-coupon-type-form]').html(function() {
            var html =
            '<div class="row" style="padding:15px;flex-direction: column;">'+
            '   <label class="control-table">기간설정</label>' +
            '   <div class="custom-form-group">' +
            '       <select data-detail-type-period>' +
            '       </select>' +
            '   </div>' +
            '</div>'
            return html;
        })
        return makeSelectBoxByMetaData([{ idx: 10, title: '10주' }], 'data-detail-type-period', '전체');

    }
})

$('[name=coupon-detail-quantity]').on('change', function(event) {
    var qty = $(this).val();
    if (qty === 'true') {
        if (coupon.qty) {
            $('#coupon-detail-quantity-count-wrap').html(function() {
            var html =
                '<input type="number" name="coupon-detail-quantity-count"' +
                ' value="' + coupon.qty + '"  min="0" max="100" step="1" limitbyte="100">';
                return html;
            })
        } else {
            $('#coupon-detail-quantity-count-wrap').html(function() {
            var html =
                '<input type="number" name="coupon-detail-quantity-count"' +
                ' min="0" max="100" step="1" limitbyte="100">';
                return html;
            })
        }

        $('[name=coupon-regist-quantity-count]').on('keyup', function(event) {
            var value = $(this).val();
            var limit = $(this).attr('limitbyte');
            var numberLength = 0;
            var check = false;

            for (var i = 0; i < value.length; i++) {
                numberLength = numberLength + 1;
                if (numberLength > parseInt(limit) || value > 100) {
                    check = true;
                    break;
                }
            }

            if (check) {
                alert('수량이 100의 자리를 넘어서거나 100개를 초과하면 안됩니다');
                $(this).val(100);
            }
        })
    } else {
        $('#coupon-detail-quantity-count-wrap').empty();
    }
})


$('[data-create-course-btn]').on('click', function() {
    courseModal.open();
})

$('[data-create-class-btn]').on('click', function() {
    classModal.open();
})

var goToRootPage = function () {
    location.href = '/admin/coupons';
}

$('[data-update-btn]').on('click', function(event){
    event.preventDefault();

    var obj_coupon = makeCouponObject();
    var obj_sub = makeCouponSubObject();
    var obj_contentType = makeCouponContentTypeObject();
    var obj_expiration = makeExpirationSubmitObject();

    var body = Object.assign(obj_coupon, obj_sub, obj_contentType, obj_expiration);
    console.log(body);
    xfetch('/admin/api/coupons/' + coupon.idx, 'PUT', body).then(function() {
        location.href = '/admin/coupons/';
    }).catch(alert);
})

$('[data-delete-btn]').on('click', function(event) {
    event.preventDefault();
    xfetch('/admin/api/coupons/' + coupon.idx, 'DELETE').then(function() {
        location.href = '/admin/coupons/';
    }).catch(alert);
})

$('[data-cancel-btn]').on('click', goToRootPage);
```