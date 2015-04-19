[ShortNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Short referenceNotNull = new Short((short)0);
		try
		{
			if(checker.isShortNotNull(this, referenceNotNull))
			{
				failer.failShortNotNull(this, "referenceNotNull");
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
		Short referenceNotNull = new Short((short)0);
		try
		{
			if(checker.isShortNotNull(this, referenceNotNull))
			{
				failer.failShortNotNull(this, "referenceNotNull", "Extra info goes here");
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
		Short referenceNull = null;
		if(checker.isShortNotNull(this, referenceNull))
		{
			failer.failShortNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortNotNullTest.testObjectNotNullFailNoMessage: Short 'referenceNotNull'(0) is NOT null.*

*ShortNotNullTest.testObjectNotNullFailMessage: Short 'referenceNotNull'(0) is NOT null. Extra info goes here.*