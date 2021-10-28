# Bargaining as per Chatterjee-Samuelson Model

This model describes the negotiation process between a buyer and a seller in order to determine a mutually acceptable sale price, for an item. We consider this situation to be analogous to the case of two parents bargaining over division of care. The main features of the model are:

*  Both Buyer and Seller have a reservation price. v\_s = Minimum price seller will accept for item. v\_b = Maximum price buyer is willing to pay for item. 
*  Each party knows its own reservation price but is uncertain of its opponents reservation price. So, each will make an estimate of partner's price drawn from a probability distribution. These distributions are known to both players.
*  Using bidding strategies B(), S(), they will make bids b, s which can be rejected if b\<s or lead to a resolution to the negotiation when b\>s. Final price P = kb + (1-k)s when b\>s.

# Parental Care Model

The aim of this model is to find out the division of labor between the male and the female when the mechanism of negotiation is the Chatterjee-Samuelson model and individuals differ in quality. 

### Assumptions :

* Bargaining is a cost free process that takes place in a 'courtship phase' before mating and investment in offspring. <!--In case of an agent based simulation, there might be a cost in terms of time wasted. As in, the courtship phase is time constrained and every unsuccessful bargain means less time to seek a new partner and try again. Not totally sure about this. Must think. -->
* Offspring require a level of care A, that is absolutely necessary for optimal offspring survival. Parents are not capable of providing A levels of care on their own.<!-- Self policing? Self enforced? Strength of dependence between A and offspring survival can be used to test whether the results of negotiation are self enforced -->
* Parents care for a fixed amount of time and there is no option of deserting once they enter the 'breeding phase'. <!-- Uniparental care is possible? It should be possible to bargain for 0 care and only provide mating. It is possible that the OSR is so skewed that there is no option for one sex to chosen for breeding again so they take whatever bargain they get the first time -->
* An individual only has knowledge of its own quality and therefore only has certain information about the amount of care it is capable of providing. It will determine its bargaining position (reservation price) based on knowledge of its own quality and its estimate of its partner's quality. 

### Variables : 

Consider an individual i (where i can be either male (m) or female (f)):


* A\_i\_res1 = Minimum amount of care i will accept from partner. Based on estimate of partner's quality. 
* A\_i\_res2 = Maximum amount of care i is capable of providing. Based on knowledge of its own quality (<A)
* A\_i\_bid = Amount of care i offers to provide during bargaining
* P(selection) = Probability that i will be chosen again to mate
* P(offer) = Probability that i will get a final offer Offr > A\_i\_res1 
* O\_i = Outside options available to i
* B(A) = Benefit from offspring when allocation = A
* C(A) = Cost of care when allocation = A
* B\_total = Total benefit to i
* j = Partner individual

### Equations :

O\_i = f(P(selection),P(offer))

B\_total = B(A) - C(A) - O\_i

A\_i\_bid = C<sup>-1</sup>(B(A\_i\_res1 + A\_i\_res2) - O\_i)


### Bargaining Dynamics :

Once a pair has been selected, they enter the courtship phase. Here, one takes the role of the Buyer and the other the Seller. Dynamics proceed similarly to the model described above. Buyer makes a bid as per strategy b = A\_i\_bid. Seller demands a price s = A\_j\_res1. If b\>s, they reach a compromise as per the equation, P = kb + (1-k)s. 




