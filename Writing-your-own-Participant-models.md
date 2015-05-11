## About

Participant models describe the behavior of individuals as a python function. They should return the raw data you expect to obtain from testing each participant.

## Function details

The behavior function should be executable without sending any arguments. Here is a function that returns "1" with probability 0.5 and "0" otherwise:

    def MyFunction():
        sample = random.random()
        if sample<0.5:
            return 1
        else:
            return 0

The function is now ready to use with Bunny:

    BehaviorModel = Participant(MyFunction)

Your function can take arguments, but they must have default values:

    def MyFunction():
        return 1
    # Okay!
    BehaviorModel = Participant(MyFunction)

    def MyFunction(ReturnValue = 1):
        return ReturnValue
    # Okay!
    BehaviorModel = Participant(MyFunction)

    def MyFunction(ReturnValue):
        return ReturnValue
    # Not okay!
    BehaviorModel = Participant(MyFunction)

If your function can't be called without arguments Bunny will still let you build experiment objects, but it will print an error when you try to use your experiment object.