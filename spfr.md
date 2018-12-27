`RegisterSod("sp.requestexecutor.js", "/_layouts/15/sp.requestexecutor.js");
//RegisterSodDep();
Vue.component("news-item", {
 props: {item: Object},
 template: "<div style='cursor: pointer;border-left: solid red 2px; padding-left: 10px; margin: 10px 0' @click='onClick'><div 

style='color: #7f7f7f; font-weight: 500'>{{ item.date }}</div><div style='font-weight: 700'>{{ item.title }}</div><div style='text-

align: justify'>{{ item.text }}</div></div>",
 methods: {
  onClick: function(){
   var dlgContainer = newE("div");
   dlgContainer.innerHTML = "<span>" + this.item.text + "</span>";
   var options = {
    title: String.format("{0}: {1}", this.item.date, this.item.title),
    html: dlgContainer
   };
   SP.UI.ModalDialog.showModalDialog(options);
  }
 }
});

new Vue({
el: "#news",
data: {
news: []
},
created: function(){
this.populateNews();
 this.news.push({id: 1, title: "test 1", date: "01.01.2018", text: "qqqq eeeee"});
this.news.push({id: 2, title: "test 2", date: "02.02.2018", text: "www eeeee"});
this.news.push({id: 3, title: "test 3", date: "03.03.2018", text: "eeeeeeeee eeeee"});
this.news.push({id: 4, title: "test 4", date: "04.04.2018", text: "a eeeee"});
this.news.push({id: 5, title: "test 5", date: "05.05.2018", text: "ssssss eeeee"});
},
methods: {
 populateNews: function(){
SP.SOD.executeFunc("sp.requestexecutor.js", "", function(){
var re = new SP.RequestExecutor(_spPageContextInfo.siteAbsoluteUrl);
debugger;
});

}
}
});`