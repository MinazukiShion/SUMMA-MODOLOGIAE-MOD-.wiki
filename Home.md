# 序言

在《红色警戒3》模组制作的浩瀚领域中，我目睹了无数萌新怀揣热情投身其中，却因缺乏 **系统** 指导而频频受挫。他们一次次提出相同的基础问题，例如如何调整单位参数、如何编写简单的脚本，或如何实现一个新颖的游戏机制。这些问题在社区中被反复解答，耗费了大量时间与精力，却未能形成清晰的知识体系。就像大家总是开玩笑的那样，每天都有十几个萌新询问：“如何解压安装包？”“如何打包mod”“如何让xxxx生产xxxx？”“如何添加其他CnC系游戏的单位？”与此同时，许多模组制作中发明发现的高级技术成果，或因传播不足而鲜为人知，或因缺乏整理而零散无序。这种现状让我深感遗憾，也促使我下定决心撰写 **《MOD学大全》** （ ***SUMMA MODOLOGIAE*** ）。

本书的创作初衷，是为《红色警戒3》的模组制作者提供一部全面、系统的参考指南，旨在解决从基础到高级的各类问题，填补知识传播的空白。我希望通过这本书，让新手能够快速入门，让资深开发者能够找到灵感与技术支持，最终推动整个模组社区的繁荣发展。

在体例上，本书深受圣多玛斯·阿奎那《神学大全》（ *SUMMA THEOLOGIAE* ）的启发，采用问答体与论述体相结合的形式。每一段落都将围绕一个具体问题展开，例如“如何为单位添加新技能？”或“如何优化模组性能？”。首先以提问的方式引出问题，随后通过详细的论述解答，涵盖理论基础、操作步骤、代码示例以及可能遇到的常见错误与解决方法。这样的结构既便于读者按需查阅，也确保了内容的逻辑清晰与知识的全面覆盖。

本书力求涵盖模组制作所需的全部知识，从基础的XML文件编辑、模型导入，到高级的Lua脚本编写、Shader特效实现，甚至包括调试技巧与优化策略。无论你是刚刚接触模组制作的新手，还是希望突破技术瓶颈的老手，我都希望《MOD学大全》能成为你案头的常备之书，助你在《红色警戒3》的模组世界中自由翱翔。

本书作者
2025年6月

# Praefatio

In vasto campo fabricationis modulorum pro *Red Alert 3*, ego spectavi innumeros novicios, ardore pleno, se devovere, tamen propter defectum directionis *systematicae* saepe frustrari. Iterum atque iterum eadem quaestiones fundamentales proponunt, ut quomodo parametris unitatum adaptentur, quomodo scripta simplicia scribantur, aut quomodo novum mechanismum ludi efficiant. Hae quaestiones in communitate saepe resolvuntur, multum temporis et vigoris consumunt, nec tamen clarum systema cognitionis formant. Sicut omnes iocose dicunt, quotidie decem aut plures novicii quaerunt: “Quomodo fasciculus decompressus instituatur?” “Quomodo modulus componatur?” “Quomodo faciam ut *xxxx* producat *xxxx*?” “Quomodo unitates ex aliis ludis *CnC* addantur?” Interea, multa inventa et res gestae technicae in fabricatione modulorum, aut propter insufficientem diffusionem ignota manent, aut propter defectum ordinis dispersa et incondita sunt. Haec condicio me vehementer paenitet, et me impulit ut scribere decreverim *SUMMA MODOLOGIAE* 

Intentio huius libri est offerre fabricatoribus modulorum pro *Red Alert 3* compendium completum et systematicum, quod omnes quaestiones, a fundamentalibus ad provectas, solvere studet, et lacunas in disseminatione cognitionis explere. Spero per hunc librum novicios celeriter initiari posse, et veteres fabricatores inspirationem et subsidium technicum invenire, ut tandem tota communitas modulorum floreat.

In structura, liber meus inspiratur a *Summa Theologiae* Sancti Thomae Aquinatis, formam quaestionum et expositionum coniungens. Quaelibet pars circa quaestionem specificam versatur, ut “Quomodo nova peritia unitati addatur?” aut “Quomodo performantia moduli optimizetur?”. Primo quaestio proponitur, deinde per expositionem accuratam resolvitur, fundamenta theoretica, gradus operativos, exempla codicis, et errores communes cum solutionibus complectens. Haec structura lectores permittit ut ex necessitate consulant, et simul logicam claritatem et cognitionis amplitudinem praestat.

Hic liber omnem cognitionem ad fabricationem modulorum necessariam complecti studet, ab editione fundamentalium documentorum XML et importatione exemplarium, usque ad scripturam provectam in Lua, effectus *Shader*, technicasque debugging et optimizationis. Sive tu es novus qui fabricationem modulorum modo incepit, sive vetus qui fines technicos superare cupit, spero ut *SUMMA MODOLOGIAE* fiat liber tuus perpetuus, qui te in mundo modulorum *Red Alert 3* libere volare sinat.

Auctor
Iunius, 2025

# Предисловие

Въ обширнѣ полѣ сътворения модалъ за *Red Alert 3*, азъ зрѣхъ многи новоначалници *новици*, съ горячимъ усердиемъ вдающе ся въ сие дѣло, но по недостатъку *системнаго* водительства често огорчаеми бываху. Пакы и пакы тѣжде основныя вопрошения предлагютъ, яко: како устроити параметри единицъ, како написати простыя скрипты, или како сътворити новъ игровой механизъмъ. Сия вопрошения въ обществѣ често рѣшаются, много врѣмене и силы изнуряюще, но не съставляюще яснаго система знанія. Яко же вси шутя глаголютъ, всякъ день десеть или болѣ новоначалникъ вопрошаютъ: «Како распаковати установочный файлъ?» «Како съставити модъ?» «Како учинити, дабы *xxxx* производи *xxxx*?» «Како приставити единицы изъ иныхъ игръ *CnC*?» Въ то же врѣмя, многи изобрѣтения и успѣхи въ техническомъ сътвореніи модалъ, или по недостатъку распространія незнаемы пребываютъ, или по недостатъку устроенія разсѣянны и неупорядочены суть. Сіе положеніе мя вельми огорчаетъ и побудило мя написати *Сумма Модологіа* (*SUMMA MODOLOGIAE*).

Сіа книга имать намѣреніе быти совершеннымъ и системнымъ руководствомъ за сътворители модалъ про *Red Alert 3*, рѣшающимъ вся вопрошенія, отъ основныихъ до предѣльныхъ, и исполняющимъ недостатъки въ распространіи знанія. Надѣюся, чрезъ сію книгу новоначалници скоро начати могутъ, а старейшины сътворители вдохновеніе и техническую подпоръ обрѣсти, дабы наконецъ все общество модалъ процвѣтетъ.

Въ устроеніи своемъ книга сія вдохновлена бысть *Суммою Богословія* Святаго Фомы Аквинскаго, соединяя вопрошенія съ разсужденіи. Кыйждо раздѣлъ около опредѣленнаго вопрошенія обращается, яко: «Како ново умѣніе единици приставити?» или «Како дѣйствіе мода усовершенствовати?». Сперва вопрошеніе предлагется, потомъ чрезъ подробное разсужденіе рѣшается, обнимая основы теоретическыя, степени дѣйствія, примѣры кодовъ, и обычныя ошибки съ ихъ рѣшеніи. Сіе устроеніе чтущимъ удобно есть по нужди искати, и вмѣстѣ логическую ясность и полноту знанія обезпечиваетъ.

Книга сія тщится обяти вся знанія, необходимая къ сътворенію модалъ, отъ основнаго редактированія файловъ XML и вношенія моделей, до предѣльнаго писанія въ Lua, сътворенія эффектовъ *Shader*, и техникъ отлаживания и усовершенствованія. Аще ли еси новоначалникъ, едва начинающій сътвореніе модалъ, или старецъ, желающій преодолѣти техническія предѣлы, надѣюся, яко *Сумма Модологіа* будетъ книга твоя всегдашняя, помощница въ свободнѣмъ пареніи въ мірѣ модалъ *Red Alert 3*.

Създатель книги
Іюнь, 2025