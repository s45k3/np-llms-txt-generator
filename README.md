# Генератор llms.txt онлайн. Собрать файл для нейросетей

> Бесплатный генератор файла llms.txt по спецификации. Заполните название, описание и разделы со ссылками, скопируйте или скачайте готовый файл. С честной оговоркой о реальной пользе.

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

**▶ Use the free online tool: [Генератор llms.txt онлайн. Собрать файл для нейросетей](https://nepolyakov.ru/tools/llms-txt-generator)** — no install, runs in your browser.

This repository holds the open-source logic behind [Генератор llms.txt онлайн. Собрать файл для нейросетей](https://nepolyakov.ru/tools/llms-txt-generator), a free marketing-engineering tool by [Nikolai Polyakov](https://nepolyakov.ru/about).

## Reference implementation

The browser logic extracted from the live tool:

```js
var secWrap = document.getElementById('sections');
    function addLink(listEl, t, u, d){
      var row=document.createElement('div'); row.className='linkrow';
      row.innerHTML='<input class="l-title" placeholder="Название ссылки" value="'+(t||'')+'" oninput="build()">'
        +'<input class="l-url" placeholder="https://..." value="'+(u||'')+'" oninput="build()">'
        +'<input class="l-desc full" placeholder="Краткое описание (необязательно)" value="'+(d||'')+'" oninput="build()">';
      listEl.appendChild(row);
    }
    function addSection(nm){
      var sec=document.createElement('div'); sec.className='section';
      var head=document.createElement('div'); head.className='sechead';
      head.innerHTML='<input class="s-name" placeholder="Название раздела, например Основные страницы" value="'+(nm||'')+'" oninput="build()">'
        +'<button class="btn del" onclick="this.closest(\'.section\').remove(); build();">Удалить</button>';
      sec.appendChild(head);
      var list=document.createElement('div'); list.className='links'; sec.appendChild(list);
      var add=document.createElement('button'); add.className='btn'; add.textContent='+ Ссылка';
      add.onclick=function(){ addLink(list); build(); };
      sec.appendChild(add);
      secWrap.appendChild(sec);
      addLink(list);
      build();
    }
    function esc(s){ return (s||'').trim(); }
    function build(){
      var name=esc(document.getElementById('name').value) || 'Название сайта';
      var summary=esc(document.getElementById('summary').value);
      var notes=esc(document.getElementById('notes').value);
      var out='# '+name+'\n';
      if(summary) out+='\n> '+summary+'\n';
      if(notes) out+='\n'+notes+'\n';
      document.querySelectorAll('#sections .section').forEach(function(sec){
        var sname=esc(sec.querySelector('.s-name').value);
        var links=[];
        sec.querySelectorAll('.linkrow').forEach(function(r){
          var t=esc(r.querySelector('.l-title').value), u=esc(r.querySelector('.l-url').value), d=esc(r.querySelector('.l-desc').value);
          if(t || u){ links.push('- ['+(t||u)+']('+(u||'#')+')'+(d?': '+d:'')); }
        });
        if(sname || links.length){
          out+='\n## '+(sname||'Раздел')+'\n\n';
          out+= links.length ? links.join('\n')+'\n' : '';
        }
      });
      document.getElementById('output').textContent=out;
    }
    function copyOut(){
      var ta=document.createElement('textarea'); ta.value=document.getElementById('output').textContent;
      document.body.appendChild(ta); ta.select();
      try{ document.execCommand('copy'); }catch(e){}
      document.body.removeChild(ta);
      var b=event.target, o=b.textContent; b.textContent='Скопировано'; setTimeout(function(){ b.textContent=o; },1500);
    }
    function downloadOut(){
      var blob=new Blob([document.getElementById('output').textContent], {type:'text/markdown;charset=utf-8'});
      var a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='llms.txt';
      document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(a.href);
    }
    addSection('Основные страницы');
```

## Related tools

- [All marketing engineering tools](https://nepolyakov.ru/tools/)
- [About the author](https://nepolyakov.ru/about) — Nikolai Polyakov

## License

[MIT](./LICENSE) © [Nikolai Polyakov](https://nepolyakov.ru)
