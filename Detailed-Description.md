+ [SentiNet](#sentinet)
+ [SentiSynSet](#sentisynset)

## SentiNet

Ahmet'in Duygu sözlüğünü yüklemek için

	a = SentiNet()

Belirli bir alana ait duygu sözlüğünü yüklemek için

	SentiNet(string fileName)
	a = SentiNet("dosya.txt");

Belirli bir synsete ait duygu synsetini elde etmek için

	SentiSynSet getSentiSynSet(String id)

## SentiSynSet

Bir SentiSynset elimizdeyken onun pozitif skorunu

	double GetPositiveScore()

negatif skorunu

	double GetNegativeScore()

polaritysini

	PolarityType GetPolarity()
