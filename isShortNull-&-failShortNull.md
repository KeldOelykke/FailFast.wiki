[ShortNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Short referenceNull = null;
		try
		{
			if(checker.isShortNull(this, referenceNull))
			{
				failer.failShortNull(this, "referenceNull");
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
	public void testObjectNullFailMessage() {
		Short referenceNull = null;
		try
		{
			if(checker.isShortNull(this, referenceNull))
			{
				failer.failShortNull(this, "referenceNull", "Extra info goes here");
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
	public void testObjectNotNullNoFail() {
		Short referenceNotNull = new Short((short)0);
		if(checker.isShortNull(this, referenceNotNull))
		{
			failer.failShortNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortNullTest.testObjectNullFailNoMessage: Short 'referenceNull'(null) is null.*

*ShortNullTest.testObjectNullFailMessage: Short 'referenceNull'(null) is null. Extra info goes here.*