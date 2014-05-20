[ObjectIsNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectIsNotNullTest.java):

    @Test(expected=FailFastException.class)
    public void testObjectIsNotNullFailNoMessage() 
    {
        Object referenceNotNull = new Object();
        if(checker.isObjectNotNull(this, referenceNotNull))
        {
            failer.failObjectNotNull(this, "referenceNotNull");
        }
    }

    @Test(expected=FailFastException.class)
    public void testObjectIsNotNullFailMessage() 
    {
        Object referenceNotNull = new Object();
        if(checker.isObjectNotNull(this, referenceNotNull))
        {
            failer.failObjectNotNull(this, "referenceNotNull", "additional info");
        }
    }

    @Test
    public void testObjectIsNotNullNoFail() 
    {
        Object referenceNull = null;
        if(checker.isObjectNotNull(this, referenceNull))
        {
            failer.failObjectNotNull(this, "referenceNull");
        }
        assertTrue("Expected referenceNull to pass the not-null check", true);
    }

