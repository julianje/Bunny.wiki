## About

DataTests formalize a procedure that you plan to apply to your data.

## Input

DataTests should take a numpy array as input. In this array, Data[i][j] corresponds from the data point from participant j from condition i.

If the experiment object only has one condition, then Bunny will send DataTests arrays with only one row. For example, consider a simple experiment with sixteen participants in one condition (See 2AFC_task example):

    from Bunny import *
    P = Participant(Behaviors.BinomialAgent(0.9))
    T = DataTest(Tests.BinomialTest())
    MyExp = Experiment(P,T)
    MyExp.SetSampleSize(16)

To see the array Bunny sends to the DataTest type

    MyExp.CollectData() # This is an internal function.

You should see something like this:

    array([[ 1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1., 1.,  0.,  1.]])

If your experiment had two conditions:

    from Bunny import *
    P1 = Participant(Behaviors.BinomialAgent(0.9))
    P2 = Participant(Behaviors.BinomialAgent(0.4))
    T = DataTest(Tests.BinomialTest())
    MyExp = Experiment([P1, P2], T)
    MyExp.SetSampleSize(16)

then CollectData() will show you something like this:

    array([[ 1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1., 1.,  1.,  1.],
           [ 1.,  0.,  0.,  0.,  1.,  0.,  1.,  0.,  0.,  1.,  0.,  1.,  0., 1.,  1.,  0.]])

## Output

The function should return a TestResult object (You can find details about TestResult objects in the API). At a minimum, the TestResult object should have a final decision value (1 or 0) that Bunny can use to calculate the experiment's power.

## Examples

### Simple test for majority:

    def MyTest(Data):
        # If more than half of the participants respond correctly return success.
        if sum(Data[0])/len(res[0])>0.5:
            decision = 1
        else:
            decision = 0
        return TestResult(decision)

### Simple test for majority and add name:

    def MyTest(Data):
        # If more than half of the participants respond correctly return success.
        if sum(Data[0])/len(res[0])>0.5:
            decision = 1
        else:
            decision = 0
        return TestResult(decision, "Testing if majority agrees")

### Simple test for majority. Add name and make sure experiment only has one condition:

    def MyTest(Data):
        NumberOfConditions = Data.shape[0]
        if Conditions != 1:
            print "MyTest only uses first condition"
            return None
        if sum(Data[0])/len(res[0])>0.5:
            decision = 1
        else:
            decision = 0
        return TestResult(decision, "Testing if majority agrees")