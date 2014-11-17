[ObjectIsNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectIsNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Object referenceNotNull = new Object();
		try
		{
			if(checker.isObjectNotNull(this, referenceNotNull))
			{
				failer.failObjectNotNull(this, "referenceNotNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}

	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailMessage() {
		Object referenceNotNull = new Object();
		try
		{
			if(checker.isObjectNotNull(this, referenceNotNull))
			{
				failer.failObjectNotNull(this, "referenceNotNull", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNullNoFail() {
		Object referenceNull = null;
		if(checker.isObjectNotNull(this, referenceNull))
		{
			failer.failObjectNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ObjectNotNullTest.testObjectNotNullFailNoMessage: Object 'referenceNotNull'(java.lang.Object@3770bdf7) is NOT null.*

*ObjectNotNullTest.testObjectNotNullFailMessage: Object 'referenceNotNull'(java.lang.Object@4ac7bf90) is NOT null. Extra info goes here.*

