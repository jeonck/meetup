<!-- 밋업 스크립트(STT 전체)를 아래 코드블록 안에 붙여넣고 커밋하면 즉시 분석·게시됩니다. 여러 개는 `---` 줄로 구분 -->
```
Microphone

 Yeah, so...



Microphone

 All right, guys, with that, let's welcome our 3rd speaker.
 Yeah, here we are.
 She's gonna talk about it from... R to leisure, building a healthcare revenue and data pipeline.
 That's fine.
 Okay.
 Yeah, good evening.
 Thank you for joining.
 I'm Vidya Bhask ready.
 I am a senior oral ERPN EPM consultant.
 So with our 2 decades of experience in the same industry.


Microphone

 Yeah.
 So, today I'll show you one informal healthcare problem, and how are we going to solve it using a full stage enterprise architecture?
 So burger is out of finance and health care, right?
 I would like to quickly introduce to 2 terms, EHR, EHR is electronic health record.
 It's a clinical system which is used to record the patient information, discharge information, and all the procedures.
 And ASE 606.


Microphone

 It's a US accounting standard, which is which is related more related to the value of complaints, and they need to bridge the gap between these two systems.
 The clinical systems and the revenue systems.
 And how do we bridge that gap using a data pipeline?
 A 4 stage data pipeline will look through that.
 I'll explain the core problem first.
 Okay.
 So, if you see this, right, on the left side, there is the PHR, which is clinical reality, and the right side is the general nature, which is the financial reality.


Microphone

 If you closely observe, there is a fundamental disconnect between the EHR and the ledger.
 So when you take the EHR system, right, EHR system, whenever a patient gets discharged from ER or whenever a diagnostic test releases a lab result, right?
 So it has its thicker price of $5000 in in this example, like it will have a complete price, which is which is a thicker price in EHR. And on the day, the day of the start, a simple operational event will be sent to the legend.


Microphone

 So if you if you don't have an automated pipeline, right?
 Let us assume for some time we don't have any automated pipeline.
 So there will be one single event dumped into the ledger, and there will be 1000000000s of events like that, right? Once, once we have 1000000s of Eli, it's very difficult to translate all those events into AC 606 complaint financial statement data.
 If anyone is from finance, right, you will be knowing the complexity of the accounting and the compliance standards that we have to meet around.


Microphone

 So you have a specific example, right?
 Stay with this example, because I'll take this problem through the end, and I'll show you how the problem gets resolved through our property.
 Right? When we have, when a patient gets distracted from, yeah, sometimes we don't have insurance status.
 And sometimes it's a self-pay mood, right?
 Additionally, the casualty receive only after 30 to 90 days.
 However, on the ledger side, if you see, right, it is not allowed.
 I cannot just go ahead and record all my $5000 under 1st for the day Geo, right?


Microphone

 So we have to have a proper estimate of the collectible revenue and whatever remaining price, right?
 And I said, 4,500 discount, which is implicit price concession, and which is very common in healthcare, right?
 We cannot record it as bad debt expense.
 We have to make sure it is recorded as inclusive price concession from the perspective of auditors.
 So, if you said one, this is one single case, if you multiply that single case into 1000000s of encounters, imagine the manual month and CSP work, the business finance team has to go through.


Microphone

 And again, a lot of topside journals, all this all this becomes bigger problem when it goes when it has a lot of volume and there is additionally audit and software.
 I show you how that will be resolved in this 4 stage architecture, right?
 Okay, so again, adding to that, like there can be multiple complex, multiple clinical systems in our modern world, not just the hospital system, there can be additionally diagnostic game systems.
 So what I'm trying to say here in this slightly, even whatever made the system, right?


Microphone

 Like epic orator will help to mention some and diagnostic lab advantage, all these are the limb systems.
 So the revenue figures are different for both of them.
 The revenue trigger for EHR is patient discharge, the revenue trigger for dynastic lab is test release.
 And if you see the next point, right, they are basically revenue drivers.
 So the way how we recognize the revenue changes based on procedure points, only gets our side.
 And here, based on test plan and those.
 If you see on both, in both the cases, there are some AFC606 clinics that we need to do when we have to send that to the ledger, right?


Microphone

 So we can commonly connect multiple clinical source system into one common reusable event to ledger backbone, which is what is a common thing which I'll be showing in the architecture.
 So this is the end to end architecture, which is kind of solution to that common data engineering problem that we have.
 I'll quickly take you to this different stages.
 So the 1st stage is source system, which the job of that 1st stage in this whole scenario is just sending a simple operational team, whether it is this church or test race.


Microphone

 It is just a simple operational event, which will be sent to the ingestion and hygiene.
 Here, I want to stop further stop a minute, like to explain one healthcare complaint standard, right?
 So protecting health data information, as most of you must be knowing, we cannot the finance ledger cannot receive all the private information of the patient.
 So that is one standard that we need to meet.
 That is a HIP area stand in the we need to meet.
 Our stage 2 takes care of that.
 It uses multiple tools along with the healthcare messaging standards.


Microphone

 It uses tools like oracle integration, cloud, new soft, any similar tool.
 And what it does is, it strips the PHI information patient, then predicted his information, and tokenizes it.
 It creates a token so that again, the token, there is a rational level of security, and it is it is maintained only in the clinical zone.
 It will not be sent to financial June.
 And under current and exceptions, that is just to handle that, like, say, if there is a power batch of 1000 because, right?
 We are not stopping the 4000 because just in case one ride lies there.


Microphone

 So that's that's our ingestion and hygiene.
 Next, next part is a revenue decision.
 Revenue engine is something it's a common AFC 606 engine.
 You can choose from any of the tools like all KRLCS.
 SAPR, AR, Zora.
 Like a lot of tools in the market, right, stream, right now.
 So what the revenue engine typically does, right?
 It will take the whole amount and it it has its reborn revenue driver.
 Like it might have some formula for a self-pake belonging to a particular region with no insurance.


Microphone

 There is one type of food. And with the insurance, there is another type of food.
 So that way it will do the portfolio grouping and it uses some statistical collection curves and it decides how much percentage needs to be recognized.
 And finally, the retroactive towards.
 Meaning like, say, for example, his patient starts in a self-pay, and he comes with an insurance card later, right?
 The price whole price changes instead of recording it as a separate event, the system will be automatically able to adjust the amount.
 And the next stage is the accounting hub and GL.


Microphone

 So instead of having those multimillion events completely in GL, we use accounting hub, which is used to have more customized accounting rules and make the GL lighter.
 So we'll send the summarize journals to GL so that GL is lighter and subleger is heavily, highly all accounting entries.
 And all these, and each, through each slide, you can notice that there is an audit lineage on control layer.
 We always make sure that from the from the time at any stage we can drill down back to the actual encounter ID, which is nothing but the visited idea of a patient.


Microphone

 Okay.
 Now we go a little bit to go into stage two, right?
 where we are going and stripping the private information of the patient, like patient name, date of birth extra, and whatever is required to for financial scenario, right?
 That that is nothing but the HIVA requirement, which is whenever we have to send all the details, right?
 We have to strip the patient details and we have to make sure that only the financial details are set.
 We can, again, the middle part shows the same thing, like stripping and tokenizing and scheme on cutoff validation.


Microphone

 We also need to make sure that the duplicate discharge even from we are not double looking the revenue because of duplicate discharge events.
 And this is the same thing which I have told in the previous life, whatever incomplete record is there, it will be quarantine, and it will be handled later.
 Just not to stop the whole match.
 So that is Keshu, where we handle the PHI information validate, valid financial information is sent to the revenue.
 Now let us come to the revenue engine.
 So we'll continue the same example here.


Microphone

 So just this is nothing but the accounting standard of AC 606, so the 5 rules, which are part of the standard accounting standard.
 We need to have performance obligations.
 We need to group the similar transactions into one contract and we need to help performance obligations and the revenue is recognized by the relative transaction device.
 I'll take you to the example.
 The 1st the right side of the slide shows you 1st 2, one, 2, 3, and 2 and 3 steps, and the 4th and 5th steps are discussed in the next slide.


Microphone

 If you see here, right?
 The portfolio that has been selected is ERLP, ERLP.
 In a specific example, but in a similar way, our revenue engine will automate the way it groups the my 1000000s of transactions, right?
 It can go good, and then accordingly apply the historical collection, girl.
 It has many drivers, all the tools offer a lot of configurability within them so that we can design our own rules and accordingly we can derive at the percentage.


Microphone

 So based on the percentage, we'll arrive at this number, what is the implicit price concession?
 You will see how the journal appears in the next life.
 Now, at this, on the day, you know, could do like $500, in this example, the payment has to be $500.
 So the complaints that we are meeting here is the $4,500 reduction.
 It is an implicit price compliance and we should not, we should make sure that it is not recorded as a bad debt expense.
 Instead, it is from auditing perspective, it is a discount that is called an implicit price concession in the revenue.


Microphone

 Okay.
 So, okay, this is for the 4th steps, 4th and fifth, right?
 Like, we are considering only daily union.
 You see that they do, right?
 There are different types of services that have been received by the patient.
 One is ER facility came, diagnostic cities can, and again, the specialized lab panel.
 So each of them, or you usually have some prizes, but after they apply the percentage properly,
 We'll get to the, we'll get the amounts, the automatic engine will automatically calculate the amounts and also the time has to well, revenue has to be recognized.


Microphone

 If you see the 1st 2 events, right, they are done on day zero.
 You can see the 3rd event, it is done on day B.
 So even the revenue timing is different.
 Which, instead of manual spreadsheets and a lot of scrambling by business plans, business teams, here, the 2 automatically calorie is based on the how it wounds.
 Okay?
 So, and again, what is the, what is, what is, how did the automatic structure help us?
 It helped us in automatically creating all the proportionate amounts based on the various performance obligations.


Microphone

 Now let us go to the next page.
 Okay, so these are, like, nothing but the retroactive throw-ups, right?
 We have seen they 0 to day thing.
 And again, on day 30, if I, if the patient comes as a, it comes with insurance card, right?
 Then there will be a payer reclassification.
 I believe the period class was self-pay, and now when the fear comes with insurance or when the patient comes with insurance card, the amount will change.


Microphone

 Even the engine will be able to automatically automatically calculate so such type of updates and it will automatically add the delta amount to the net revenue.
 If you see the net revenue here, 500 is has got the 700 rule of added and it has 1200.
 So in the same way, again on day 45, right?
 Day 45 is the one when actual cash is received from the insurance company.
 So then the actual cash is uplied and our opening air becomes zero.
 So all these things are automatically calculated used using all the rules that we define and the systems are very configurable systems that we have.


Microphone

 Okay.
 Now, we discussed about the stage two, the ingestion and how we are stripping off the data. And again, the stage 3 was revenue, accounting engine, which I typically took you through all the rules and how we how configurable the tools can be.
 And after that, now once we have all the revenue recognition timelines, right?
 We'll come to G.
 So before GL, we just have an additional additional thing called as accounting.
 It is accounting hub an Oracle.


Microphone

 It is called as SAP Finance, also has some module.
 There were a lot of modules.
 I mean, there are a lot of tools in market to use all lot of accounting rules, customized accounting rules, and again, summarize them and send to the lecture.
 So in this scenario, if you see it here, right?
 So this is the this is the accounting and I will not go much into finance here.
 There are a lot of numbers.
 This is accounting entry that gets, we are created one day to 0 to 3.
 On day 30 when insurance comes up again, the offset accounts are used and then our accounting entry makes sure that 100 is recorded.


Microphone

 The additional 702 is recorded there.
 And when cash comes in, our open ear becomes 0 and the cash is 1200.
 That way, the total total loop is closed there, right?
 The accounts are balanced out.
 The accounting temperature, it mainly makes sure that all the balanced and resource sent, and in some scenarios, there will be some stringent requirements like a specific region should have a specific accounting, right?
 All those low-level accounting rules can also be mentioned in, and you can also be configured in accounting group, and all that heavy lifting is done by accounting, up, keeping our general ledger, safe, lighter, and clean.


Microphone

 So once you see the general engine in this scenario, it receives one clean summary general birthday.
 So this will you'll see the essence of this mostly when the scale or volume of the transactions are increased, right?
 When there are a lot of million, a lot of transactions, then it can help really help to have a summarized journal.
 At each stage, we'll have a drilldown capability.
 Right from general nature journal, we'll have, we can drill down to the, to the end from the rally or visit ID, which we start to change started in the 1st flight.


Microphone

 Okay.
 So now, after going through the, I mean, the problem and the solution, right, what are, if you are planning to implement the same architecture, what are the points that you need to take care of?
 So you see that, right?
 The item of 10 C and quarantine.
 So that is one important thing.
 The main thing that needs to be taken care is, if if if EHR systems, which commonly do, right, they file duplicate deals.
 We need to make sure that we quarantine all those suplicate events and make sure that the revenue is not doubled.


Microphone

 I need to take care of that part.
 And decoupled rate governance.
 We try to separate all the clinical data from revenue data, right?
 You need to make sure that those type of decoupling, like, for example, you have an account writing, which comes from the EHR system.
 You need to clearly make sure that you create a surrogate token and then send it to financial data.
 You should maintain that you come in the clinical system, you should not get all those details into financial system.
 That decoupling needs to be maintained.


Microphone

 And at every stage, automated 3 very consideration has to be maintained.
 Like each day, once you have get the data from clinical system to financial system, instead of just waiting for month, it is recommended to do it.
 Daily reconciliation in forms of reports and stuff like that.
 And, of course, the complaints, right?
 On the case, the HPIA complaints is very mandatory, and you need to make sure that the protected health information is stripped right before the grid, and it will not even enter the ERP bounding.


Microphone

 Because once it enters ERP boundary, all the other systems also need to be compliant.
 So those are the whole production key points that you need to take care if you are planning to implement this architecture.
 Now, I want you to go ahead with free takers, right?
 Always keep your architecture when you're addressing these type of compliances and challenges, right?
 Always keep your architecture even though they're not spreadsheet.
 And also centralize the ASCTV of this complexity.


Microphone

 Whatever may be the number of legacy systems you have, whatever may be, the number of clinical systems that you have, right?
 All your very new configurations should be centralized and that's where I was trying to show, right?
 Like multiple clinical systems where EHR links all needs to be drilled down to one revenue backboard, which can, again, translate the details into general nature.
 So decouple volume from Gmail.
 That's what we are doing using the accounting company.
 We are we are kind of decoupling all the uh, all the major sub-leger transactions, which have which are lot involved, and we are trying to send a summarized information.


Microphone

 That's where we decouple all the stress to accounting come and keep the general agenda.
 And always, though we keep it lighter, right?
 Just one point to notice whatever $1000000 adjustment that has been done, multimillion adjustments are, then we can read up to the encounter writing, and we can easily know the auditors or whoever has planning team can easily know to which particular copay or which particular region has created, which particular portfolio group has created that particular adjustment.


Microphone

 So those kind, that kind of on it, drill down is available in this architecture, and we will be done with the manual eggs and waterfalls and all that.
 Okay, I think that's the whole architecture.
 There were a lot of numbers, and I'm not sure if I, I tried my best to convey really questions about it.



```
