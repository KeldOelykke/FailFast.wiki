[LongNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Long referenceNotNull = new Long(0);
		try
		{
			if(checker.isLongNotNull(this, referenceNotNull))
			{
				failer.failLongNotNull(this, "referenceNotNull");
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
		Long referenceNotNull = new Long(0);
		try
		{
			if(checker.isLongNotNull(this, referenceNotNull))
			{
				failer.failLongNotNull(this, "referenceNotNull", "Extra info goes here");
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
		Long referenceNull = null;
		if(checker.isLongNotNull(this, referenceNull))
		{
			failer.failLongNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongNotNullTest.testObjectNotNullFailNoMessage: Long 'referenceNotNull'(0) is NOT null.*

*LongNotNullTest.testObjectNotNullFailMessage: Long 'referenceNotNull'(0) is NOT null. Extra info goes here.*