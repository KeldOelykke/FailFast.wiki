[ShortGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		short valueA = 125;
		short valueB = 124;
		try
		{
			if(checker.isShortGreater(this, valueA, valueB))
			{
				failer.failShortGreater(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		short valueA = 125;
		short valueB = 124;
		try
		{
			if(checker.isShortGreater(this, valueA, valueB))
			{
				failer.failShortGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		short valueA = 122;
		short valueB = 123;
		if(checker.isShortGreater(this, valueA, valueB))
		{
			failer.failShortGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortGreaterTest.testComparableGreaterFailMessage: Short 'valueA'(125) is greater than Short 'valueB'(124). Extra info goes here.*

*ShortGreaterTest.testComparableGreaterFailNoMessage: Short 'valueA'(125) is greater than Short 'valueB'(124).*