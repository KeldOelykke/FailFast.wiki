[ObjectIsNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectIsNullTest.java):

    @Test(expected=FailFastException.class)
    public void testObjectIsNullFailNoMessage() 
    {
        Object referenceNull = null;
        if(checker.isObjectNull(this, referenceNull))
        {
            failer.failObjectNull(this, "referenceNull");
        }
    }

    @Test(expected=FailFastException.class)
    public void testObjectIsNullFailMessage() 
    {
        Object referenceNull = null;
        if(checker.isObjectNull(this, referenceNull))
        {
            failer.failObjectNull(this, "referenceNull", "additional info");
        }
    }

    @Test
    public void testObjectIsNullNoFail() 
    {
        Object referenceNotNull = new Object();
        if(checker.isObjectNull(this, referenceNotNull))
        {
            failer.failObjectNull(this, "referenceNotNull");
        }
        assertTrue("Expected referenceNotNull to pass the null check", true);
    }